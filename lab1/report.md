# Отчёт по лабораторной работе №1. HA PostgreSQL Cluster

[Постановка лабораторной работы](task.pdf) · [Исходные файлы](src/)

## Цель работы

Развернуть высокодоступный кластер PostgreSQL с помощью Patroni, настроить репликацию между двумя узлами и организовать подключение к базе данных через HAProxy. Проверить, что при отключении ведущего узла оставшийся узел принимает на себя его роль, а после возвращения отключённого узла данные автоматически синхронизируются.

## 1. Развёртывание кластера PostgreSQL

### 1.1. Подготовка Docker-образа

Первые две части работы по развёртыванию кластера из двух узлов и проверке репликации выполняли локально на macOS с Docker. Третью часть с настройкой HAProxy и итоговое задание по проверке отказоустойчивости выполняли на виртуальной машине с той же конфигурацией кластера.

Для начала подготовили [Dockerfile](src/Dockerfile) на основе образа `postgres:15`. Patroni должен иметь доступ к исполняемым файлам PostgreSQL, чтобы самостоятельно управлять процессом СУБД. Поэтому в образ установили системные зависимости, создали виртуальное окружение Python в `/opt/patroni-venv` и установили `patroni[zookeeper]` и `psycopg2-binary`.

В образ также скопировали два конфигурационных файла Patroni и добавили путь к виртуальному окружению в `PATH`. Контейнеры запускаются от пользователя `postgres`.

### 1.2. Подготовка Docker Compose и конфигураций Patroni

В [docker-compose.yml](src/docker-compose.yml) описали три сервиса.

| Сервис | Образ | Назначение |
| --- | --- | --- |
| `pg-master` | `rawr-postgres-patroni:15` | Первый узел PostgreSQL |
| `pg-slave` | `rawr-postgres-patroni:15` | Второй узел PostgreSQL |
| `zoo` | `confluentinc/cp-zookeeper:7.7.1` | Хранение состояния кластера и координация выбора лидера |

Оба узла PostgreSQL используют один Docker-образ. Для запуска Patroni подготовили отдельные конфигурации [postgres0.yml](src/postgres0.yml) и [postgres1.yml](src/postgres1.yml). Данные каждого узла хранятся в отдельном Docker volume. Все сервисы находятся в общей сети Docker.

| Параметр | Первый узел | Второй узел |
| --- | --- | --- |
| Имя в Patroni | `postgresql0` | `postgresql1` |
| Адрес PostgreSQL в сети Docker | `pg-master:5432` | `pg-slave:5432` |
| Адрес для подключения с хоста | `127.0.0.1:5433` | `127.0.0.1:5434` |
| REST API Patroni | `pg-master:8008` | `pg-slave:8008` |
| Каталог данных | `/var/lib/postgresql/data/postgresql0` | `/var/lib/postgresql/data/postgresql1` |

В конфигурациях обоих узлов указали одно имя кластера `my_cluster` и адрес ZooKeeper `zoo:2181`. Включили синхронный режим репликации (`synchronous_mode: true`), использование replication slots и `pg_rewind`. PostgreSQL настроен на потоковую передачу журнала предзаписи (WAL) с возможностью чтения данных на реплике (`hot_standby: "on"`).

В примере из методички для хранения WAL используется параметр `wal_keep_segments`. В PostgreSQL 15 этот параметр называется `wal_keep_size`, поэтому установили значение `128MB`, соответствующее восьми стандартным сегментам по 16 МБ. [Описание изменения в PostgreSQL 13](https://www.postgresql.org/docs/13/release-13.html)

### 1.3. Запуск кластера

Из каталога `lab1/src` запустили сборку образа и развёртывание контейнеров.

```bash
docker compose up -d --build
docker compose ps
```

Docker успешно собрал образ, создал сеть `src_default` и два тома для данных PostgreSQL. В выводе `docker compose ps` все три контейнера имеют статус `Up`.

![Сборка образа и запуск трёх контейнеров](screenshots/1-containers.png)

### 1.4. Проверка распределения ролей

Чтобы узнать состояние кластера и фактическую роль каждого узла, воспользовались утилитой `patronictl`. Дополнительно просмотрели логи всех трёх контейнеров.

```bash
docker compose exec pg-master patronictl -c /postgres0.yml list
docker compose logs --tail=10 pg-master pg-slave zoo
```

На локальном стенде роли распределились следующим образом.

| Узел | Роль | Состояние | Отставание |
| --- | --- | --- | --- |
| `pg-master` (`postgresql0`) | `Sync Standby` | `streaming` | 0 |
| `pg-slave` (`postgresql1`) | `Leader` | `running` | — |

Лидером стал `pg-slave`, поскольку Patroni определяет роли узлов в ходе выбора лидера через ZooKeeper. В логах `pg-slave` видны сообщения `the leader with the lock`, а `pg-master` сообщает, что следует за лидером `postgresql1`. В журнале ZooKeeper видны загрузка состояния и запуск обработки запросов. Нулевое отставание в `patronictl list` показывает, что на момент проверки реплика успела получить и применить изменения.

![Распределение ролей и логи PostgreSQL, Patroni и ZooKeeper](screenshots/2-cluster-roles.png)

## 2. Проверка репликации

### 2.1. Запись данных на лидере

Для работы с базой использовали `psql` внутри контейнеров. Поскольку лидером стал `pg-slave`, подключились к нему.

```bash
docker compose exec pg-slave psql -h 127.0.0.1 -U postgres -d postgres
```

Создали таблицу `lab1_replication` с двумя столбцами и добавили три строки.

```sql
CREATE TABLE lab1_replication (
    id INTEGER PRIMARY KEY,
    message TEXT NOT NULL
);

INSERT INTO lab1_replication VALUES
    (1, 'Hello world'),
    (2, 'test'),
    (3, 'i want good mark');

SELECT * FROM lab1_replication ORDER BY id;
```

Команды выполнились успешно. PostgreSQL сообщил `CREATE TABLE` и `INSERT 0 3`, а запрос `SELECT` вернул все три строки.

![Создание таблицы и запись данных на pg-slave](screenshots/3-leader-data.png)

### 2.2. Чтение данных на реплике

Затем подключились к `pg-master`, который в этот момент являлся синхронной репликой.

```bash
docker compose exec pg-master psql -h 127.0.0.1 -U postgres -d postgres
```

```sql
SELECT * FROM lab1_replication;
```

На втором узле обнаружили ту же таблицу с теми же тремя строками. Создание таблицы и вставка записей были выполнены только на лидере, поэтому результат подтверждает, что структура таблицы и её содержимое автоматически передались на реплику.

![Чтение реплицированных данных на pg-master](screenshots/4-replica-data.png)

### 2.3. Проверка запрета записи на реплике

Оставшись в подключении к `pg-master`, попытались вставить ещё одну строку.

```sql
INSERT INTO lab1_replication VALUES (4, 'Replica write test');
```

Получили ожидаемую ошибку `ERROR: cannot execute INSERT in a read-only transaction`. Следовательно, при текущем распределении ролей реплика позволяет читать данные, а запросы на запись разрешены на лидере.

![Отказ PostgreSQL при попытке записи на реплику](screenshots/5-replica-readonly.png)

## 3. Настройка HAProxy

### 3.1. Подключение балансировщика

При прямом подключении к PostgreSQL клиенту нужно знать, какой из узлов сейчас является лидером. Чтобы использовать один адрес независимо от распределения ролей, добавили HAProxy.

Сервис описали в отдельном файле [docker-compose.haproxy.yml](src/docker-compose.haproxy.yml). Это позволяет запустить базовый кластер самостоятельно и при необходимости дополнить его балансировщиком. Полный стенд разворачивается из `lab1/src` следующей командой.

```bash
docker compose -f docker-compose.yml -f docker-compose.haproxy.yml up -d --build
```

Контейнер HAProxy использует образ `haproxy:3.0`. Его конфигурация [haproxy.cfg](src/haproxy.cfg) монтируется в контейнер в режиме только для чтения. Для SQL-подключений используется TCP-порт `5432` внутри сети Docker, опубликованный на хосте как `127.0.0.1:15432`. Веб-интерфейс статистики доступен на `http://127.0.0.1:17000/`.

В секции `listen postgres` перечислены оба узла PostgreSQL. Каждые три секунды HAProxy проверяет доступность серверов через REST API Patroni на порту `8008` и ожидает HTTP-код `200`. Для направления SQL-трафика подходит текущий primary, удерживающий блокировку лидера. После трёх неудачных проверок узел исключается из маршрутизации, после двух успешных может быть возвращён в неё.

Перед запуском предварительно проверили синтаксис в контейнере HAProxy с помощью команды `haproxy -c -V -f /usr/local/etc/haproxy/haproxy.cfg`. Проверка завершилась сообщением `Configuration file is valid`.

![Проверка синтаксиса конфигурации HAProxy](screenshots/haproxy-config-validation.png)

### 3.2. Проверка состояния узлов и подключения через HAProxy

На виртуальной машине проверили работу полного кластера. В веб-интерфейсе HAProxy узел `pg-slave` отмечен зелёным и возвращает `L7OK/200`. Узел `pg-master` отмечен красным и возвращает `L7STS/503`, поскольку в данном эксперименте он является репликой и не подходит для маршрутизации запросов к primary.

![Статистика HAProxy до отключения лидера](screenshots/6-haproxy-stats.png)

В `patronictl list` видим, что `pg-slave` имеет роль `Leader`, а `pg-master` — `Sync Standby`. Оба узла находятся на временной линии PostgreSQL `TL 1`, отставание реплики равно нулю.

![Распределение ролей на стенде с HAProxy](screenshots/7-haproxy-cluster-roles.png)

Для подключения через HAProxy использовали `psql` внутри контейнера `pg-master`, указав в качестве адреса сервиса `haproxy`. При работе с кластером на виртуальной машине использовали сокращение `dc`, а в отчёте приведена полная команда Docker Compose с обоими файлами конфигурации.

```bash
docker compose -f docker-compose.yml -f docker-compose.haproxy.yml exec -T pg-master \
    env PGPASSWORD=postgres psql -h haproxy -p 5432 -U postgres -d postgres \
    -c "SELECT inet_server_addr(), pg_is_in_recovery();"
```

Запрос вернул внутренний IP-адрес сервера `172.18.0.4` и значение `f` для `pg_is_in_recovery()`. Это подтверждает, что HAProxy направил подключение на ведущий узел PostgreSQL. Через то же подключение создали тестовую таблицу и добавили исходную запись для эксперимента с отказом.

```sql
CREATE TABLE IF NOT EXISTS failover_test (
    id SERIAL PRIMARY KEY,
    message TEXT
);

INSERT INTO failover_test (message) VALUES ('Before failover');
SELECT * FROM failover_test;
```

В таблице появилась строка с `id = 1` и сообщением `Before failover`.

![Подключение через HAProxy и создание исходной записи](screenshots/8-haproxy-connection.png)

## 4. Задание. Проверка отказоустойчивости и восстановления репликации

### 4.1. Остановка лидера

Следующим шагом проверили, что будет с кластером, если отключить текущий ведущий узел `pg-slave`.

```bash
docker stop pg-slave
```

В Docker Desktop видно, что контейнер `pg-slave` остановлен, а остальные сервисы продолжают работать. В логах `pg-master` появились сообщения `the leader with the lock`. Patroni повысил бывшую реплику до лидера.

![Остановка pg-slave и логи нового лидера pg-master](screenshots/9-leader-failover.png)

В `patronictl list` новым лидером стал `pg-master`, а значение `TL` изменилось с `1` на `2`. При повышении реплики PostgreSQL создаёт новую временную линию WAL. В статистике HAProxy теперь `pg-master` отмечен зелёным (`L7OK/200`), а остановленный `pg-slave` — красным (`L4TOUT`, тайм-аут подключения).

![Роли Patroni и статистика HAProxy после переключения](screenshots/10-failover-haproxy.png)

### 4.2. Чтение и запись после переключения

Снова подключились через HAProxy по тому же адресу `haproxy:5432`. Исходная запись `Before failover` сохранилась. Затем добавили новую строку.

```sql
INSERT INTO failover_test (message)
VALUES ('After failover via HAProxy')
RETURNING *;
```

Запись была добавлена с `id = 34`. Для проверки выполнили следующие запросы через HAProxy.

```sql
SELECT pg_is_in_recovery();
SELECT * FROM failover_test ORDER BY id;
```

Первый запрос вернул `f`, а второй — обе строки. Значит, после отключения исходного лидера стало возможно читать прежние данные и записывать новые через HAProxy.

| id | message |
| ---: | --- |
| 1 | Before failover |
| 34 | After failover via HAProxy |

![Чтение исходных и новых данных через HAProxy после отказа](screenshots/11-haproxy-read-write.png)

### 4.3. Возвращение узла и восстановление репликации

Последним этапом выполнили дополнительный вариант задания — проверили, получит ли отключённый узел данные, которые были записаны во время его отсутствия. Включили бывший лидер обратно.

```bash
docker start pg-slave
```

После запуска снова проверили состояние кластера с помощью `patronictl list`, затем подключились напрямую к восстановленному узлу `pg-slave`.

```bash
docker compose -f docker-compose.yml -f docker-compose.haproxy.yml exec pg-master \
    patronictl -c /postgres0.yml list
docker compose -f docker-compose.yml -f docker-compose.haproxy.yml exec pg-slave \
    env PGPASSWORD=postgres psql -h pg-slave -U postgres -d postgres
```

На этом узле выполнили запросы для проверки роли и данных.

```sql
SELECT pg_is_in_recovery();
SELECT * FROM failover_test ORDER BY id;
```

Результат проверки показал следующее.

| Проверка | Результат |
| --- | --- |
| Роль `pg-master` | `Leader` |
| Роль `pg-slave` | `Sync Standby` |
| Состояние реплики | `streaming` |
| Временная линия обоих узлов | `TL 2` |
| Отставание реплики | 0 |
| `pg_is_in_recovery()` на `pg-slave` | `t` |
| Данные таблицы `failover_test` | Обе строки, с `id = 1` и `id = 34` |

![Вернувшийся pg-slave синхронизирован с новым лидером и содержит обе записи](screenshots/12-replication-restored.png)

Таким образом, после возвращения бывшего лидера Patroni автоматически подключил его в качестве реплики. Запись `After failover via HAProxy`, созданная в его отсутствие, появилась на восстановленном узле без ручного копирования данных. Дополнительный вариант задания выполнен.

## Ответы на дополнительные вопросы

1. **В чём разница между `expose` и `ports` в Docker Compose?**

   `expose` документирует внутренний порт контейнера, при этом публикации порта на хосте не происходит. В общей сети сервисы могут обращаться к прослушиваемым портам друг друга и без директивы `expose`. `ports` позволяет сопоставить порт контейнера с портом хоста. Например, в нашей конфигурации HAProxy обращается к Patroni по `pg-master:8008`, а клиент с хоста может напрямую подключаться к PostgreSQL первого узла по `127.0.0.1:5433`. [Документация Docker Compose](https://docs.docker.com/reference/compose-file/workload-spec/#expose)

2. **Будет ли образ пересобран при перезапуске Compose-проекта, в том числе после изменения `postgresX.yml` или `Dockerfile`?**

   При обычном `docker compose restart` контейнеры перезапускаются с уже созданным образом. Образ автоматически не пересобирается даже при изменении файлов конфигурации Patroni или самого Dockerfile. В нашем случае конфигурации попадают в образ на этапе сборки через `COPY`, поэтому для применения изменений нужно пересобрать образ и пересоздать контейнеры. Это можно сделать командой `docker compose up -d --build`, а для полного стенда — указать оба Compose-файла. При сборке Docker повторно выполняет изменившиеся инструкции и зависимые от них слои. [Документация Docker Compose](https://docs.docker.com/reference/cli/docker/compose/build/)

   Для уже инициализированного кластера также важно учитывать, что секция `bootstrap.dcs` используется при начальной настройке. Изменения динамической конфигурации действующего кластера применяются через `patronictl edit-config`. [Документация Patroni](https://patroni.github.io/latest/yaml_configuration.html#bootstrap-configuration)

## Выводы

В ходе работы развернули кластер из двух экземпляров PostgreSQL под управлением Patroni и ZooKeeper. Проверили автоматический выбор лидера, передачу таблицы и данных на синхронную реплику, а также запрет записи на реплике.

С помощью HAProxy организовали единую точку подключения к кластеру. При остановке ведущего узла другой узел автоматически стал лидером, после переключения через HAProxy снова стали доступны операции чтения и записи. После запуска отключённый сервер вернулся в роли синхронной реплики и получил данные, записанные во время его отсутствия. Время простоя во время переключения не измерялось.
