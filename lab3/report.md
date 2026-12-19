# Лабораторная работа № 3. Ansible и Caddy
 
**Вариант выполнения** — локальная виртуальная машина, задания 1 и 2а.

[Постановка лабораторной работы](task.pdf) · [Исходные файлы](src/)

## Цель работы

Научиться выполнять разовые команды Ansible, объединять их в плейбуки и выносить настройку сервиса в отдельную роль. Для проверки результата нужно проследить изменение содержимого файла, развернуть собственную страницу и проверить ответы Caddy по HTTPS.

## 1. Подготовка виртуальной машины

Работа выполнялась в Ubuntu Desktop 22.04.5 LTS на виртуальной машине `Ubuntu-lab3` в Oracle VirtualBox. На основном компьютере с Windows для подключения использовался PowerShell. Виртуальная машина подключена к сети через NAT.

| Служба | Адрес со стороны Windows | Порт в Ubuntu | Назначение |
| --- | --- | ---: | --- |
| SSH | `127.0.0.1:2222` | 22 | Управление виртуальной машиной |
| HTTP | `localhost:8080` | 80 | Проверка сайта и перенаправления |
| HTTPS | `localhost:8443` | 443 | Доступ к сайту по защищённому соединению |

![Виртуальная машина в VirtualBox](screenshots/00-VB.png)


В Ubuntu установлен и запущен сервер OpenSSH.

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
systemctl is-active ssh
```

Подключение из PowerShell выполнялось через порт 2222.

```powershell
ssh -p 2222 vboxuser@127.0.0.1
```

![Проверка SSH](screenshots/01-ssh.png)

SSH использовался для входа из Windows. Сам Ansible запускался в Ubuntu и управлял той же виртуальной машиной через локальное подключение. Поэтому в инвентаре Ansible указан адрес `localhost`.

## 2. Установка и настройка Ansible

### 2.1. Подготовка рабочего каталога

Пакет Ansible установлен в отдельное виртуальное окружение Python. Рабочие файлы размещены в каталоге `~/lab3/src`.

```bash
sudo apt install python3-pip python3-venv curl -y
python3 -m venv ~/.venvs/lab3
source ~/.venvs/lab3/bin/activate
python3 -m pip install ansible
mkdir -p ~/lab3/src/inventory
cd ~/lab3/src
```

В [ansible.cfg](src/ansible.cfg) указан путь к инвентарю. После первого запуска для модулей явно задан системный интерпретатор Python, чтобы исключить автоматический выбор интерпретатора из виртуального окружения.

```ini
[defaults]
inventory = inventory/hosts
interpreter_python = /usr/bin/python3
```

В файле [inventory/hosts](src/inventory/hosts) создана группа `my_servers` с одним узлом.

```ini
[my_servers]
local_server ansible_host=localhost
```

Для проверки выполнена команда с параметром `-c local`.

```bash
ansible my_servers -m ping -c local
```

Узел `local_server` вернул `SUCCESS` и `pong`. Модуль успешно выполнился, состояние системы не изменилось.

![Проверка Ansible](screenshots/02-ansible.png)

### 2.2. Разовые команды Ansible

Модуль `shell` записал строку в домашний каталог пользователя. Команды `ls` и `cat` позволили проверить путь к файлу и его содержимое. Для удаления использован модуль `file` с параметром `state=absent`.

```bash
ansible my_servers -c local -m shell -a 'echo test_file_content > $HOME/test.txt'
ls -l ~/test.txt
cat ~/test.txt
ansible my_servers -c local -m file -a 'path=$HOME/test.txt state=absent'
ls -l ~/test.txt
```

До удаления файл `/home/vboxuser/test.txt` содержал строку `test_file_content`. После удаления Ansible вернул состояние `absent`, а повторный вызов `ls` подтвердил отсутствие файла.

![Операции с файлом](screenshots/03-adhoc.png)

## 3. Установка Caddy через роль Ansible

### 3.1. Структура роли

Из рабочего каталога создана роль `caddy_deploy`.

```bash
mkdir -p roles
cd roles
ansible-galaxy init caddy_deploy
ls -R caddy_deploy
```

![Структура роли](screenshots/04-role.png)

В ходе работы использованы четыре файла роли.

| Файл | Назначение |
| --- | --- |
| [tasks/main.yml](src/roles/caddy_deploy/tasks/main.yml) | Установка пакетов, размещение сайта и применение конфигурации |
| [vars/main.yml](src/roles/caddy_deploy/vars/main.yml) | Имя сайта, путь к журналу и уровень журналирования |
| [templates/Caddyfile.j2](src/roles/caddy_deploy/templates/Caddyfile.j2) | Шаблон конфигурации Caddy |
| [files/index.html](src/roles/caddy_deploy/files/index.html) | Собственная HTML-страница для задания 2а |

### 3.2. Первый запуск плейбука

На первом этапе роль устанавливала зависимости, загружала ключ репозитория Caddy, подключала источники `deb` и `deb-src`, затем обновляла список пакетов и устанавливала веб-сервер.

[Плейбук caddy_deploy.yml](src/caddy_deploy.yml) расположен рядом с файлом конфигурации Ansible и каталогом roles.

```yaml
---
- name: Install and configure Caddy webserver
  hosts: my_servers
  connection: local
  roles:
    - caddy_deploy
```

Перед запуском проверен синтаксис. Параметр `-b` включает повышение привилегий, а `-K` запрашивает пароль sudo.

```bash
ansible-playbook --syntax-check caddy_deploy.yml
ansible-playbook caddy_deploy.yml -b -K
```

При первом запуске Ansible успешно выполнил шесть задач с учётом сбора сведений об узле. Пять задач изменили состояние системы. Итоговая сводка — `ok=6 changed=5 unreachable=0 failed=0`.

![Первый запуск роли](screenshots/05-caddy-install.png)

### 3.3. Проверка стандартной страницы

```bash
caddy version
systemctl is-active caddy
curl -I http://localhost
```

Установлена версия Caddy 2.11.9. Служба находилась в состоянии `active`. До настройки перенаправления сервер вернул `HTTP/1.1 200 OK` и заголовок `Server: Caddy`. Через адрес `http://localhost:8080` в Windows открылась стандартная страница.

![Проверка Caddy после установки](screenshots/06-caddy-default.png)

![Дополнительная проверка стандартной страницы](screenshots/06-caddy-default-2.png)

## 4. Шаблон Caddyfile, HTTPS и журнал запросов

### 4.1. Переменные и шаблон Jinja2

В локальном варианте лабораторной работы сайт доступен по имени `localhost`. Сертификат выдаёт внутренний центр сертификации Caddy. Публичный домен для стенда не регистрировался.

В файле переменных роли заданы параметры сайта и журнала.

```yaml
---
domain_name: localhost
log:
  file: /var/log/caddy/caddy_access.log
  level: "INFO"
```

Модуль `template` подставляет значения `{{ domain_name }}`, `{{ log.file }}` и `{{ log.level }}` в шаблон. При первоначальной настройке HTTPS корнем сайта был каталог `/usr/share/caddy`. В итоговой версии шаблона для задания 2а используется `/var/www/lab3`.

![Настройка шаблона](screenshots/07-caddy-template.png)

Директива `tls internal` включает выпуск локального сертификата. Параметр `skip_install_trust` отключает автоматическое добавление корневого сертификата в хранилища доверия. Для обращения из Windows с заголовком `Host: localhost:8080` предусмотрено перенаправление на порт 8443. Для запросов внутри Ubuntu используется стандартный порт HTTPS 443.

### 4.2. Применение конфигурации

К задачам установки добавлены создание каталога `/var/log/caddy` с владельцем `caddy`, формирование `/etc/caddy/Caddyfile` и перечитывание конфигурации службы. Параметр `validate` запускает `caddy adapt` перед заменой файла, чтобы проверить синтаксис шаблона после подстановки переменных.

```bash
ansible-playbook caddy_deploy.yml -b -K
```

На этом этапе получено `ok=9 changed=3 unreachable=0 failed=0`. Ранее выполненные задачи установки пакетов и подключения репозитория вернули `ok`. Изменения внесли три новые задачи.

![Применение конфигурации](screenshots/08-caddy-config.png)

### 4.3. Проверка HTTP и HTTPS

Для проверки цепочки сертификатов в curl использован открытый сертификат локального центра Caddy.

```bash
cat /etc/caddy/Caddyfile
systemctl is-active caddy
sudo cat /var/lib/caddy/.local/share/caddy/pki/authorities/local/root.crt > ~/lab3-root.crt
curl --cacert ~/lab3-root.crt -I https://localhost/
curl -I http://localhost/
```

| Проверка внутри ВМ | Полученный результат |
| --- | --- |
| Состояние службы | `active` |
| HTTPS с проверкой сертификата | `HTTP/2 200` |
| Перенаправление с HTTP | `HTTP/1.1 308 Permanent Redirect` |
| Адрес назначения | `Location: https://localhost/` |

![Проверка конфигурации и HTTPS](screenshots/09-https-check.png)

![Продолжение проверки HTTPS и HTTP](screenshots/09-https-check-2.png)

### 4.4. Журнал и проверка в браузере

```bash
sudo ls -l /var/log/caddy/
sudo tail -n 3 /var/log/caddy/caddy_access.log
```

В JSON-журнале обнаружена запись о запросе с адреса `127.0.0.1`. Поля записи содержали метод `HEAD`, путь `/`, протокол `HTTP/2.0` и статус `200`. Метод HEAD соответствует проверке через `curl -I`, при которой клиент запрашивает только заголовки.

![Запись журнала Caddy](screenshots/10-caddy-logs.png)

При первом открытии сайта из Windows браузер предупредил о недоверенном сертификате. Для проверки в Firefox внутри Ubuntu использован открытый сертификат локального центра Caddy. Итоговая страница открылась по адресу `https://localhost/` с индикатором защищённого соединения.

![Проверка защищённого соединения в браузере](screenshots/11-https-browser.png)

## 5. Задание 1. Создание, изменение и удаление файла

Разовые операции из раздела 2.2 перенесены в [file_demo.yml](src/file_demo.yml). Перед удалением добавлено изменение содержимого и повторное чтение файла. Плейбук запускается от имени `vboxuser`, поскольку рабочий файл находится в домашнем каталоге этого пользователя.

```bash
ansible-playbook --syntax-check file_demo.yml
ansible-playbook file_demo.yml
```

Перед созданием модуль `stat` проверяет, свободен ли путь. Если файл уже существует, плейбук останавливается до записи. Модуль `copy` создаёт файл и впоследствии обновляет его. Результаты чтения сохраняются через `register`. Условия `failed_when` сверяют значения с ожидаемыми и проверяют, что текст действительно изменился.

| Проверка | Фактический результат |
| --- | --- |
| Путь | `/home/vboxuser/test.txt` |
| До изменения | `test_file_content` |
| После изменения | `updated_file_content` |
| Существование файла после удаления | `False` |

Итоговая сводка — `ok=9 changed=3 unreachable=0 failed=0`. Три изменения соответствуют созданию, перезаписи и удалению файла. Операции чтения и проверки состояния не меняют файловую систему.

![Выполнение файлового плейбука](screenshots/12-file-playbook.png)

## 6. Задание 2а. Собственная страница и HTTP-заголовки

### 6.1. Размещение сайта

В роль добавлены задачи `Create website directory` и `Deploy custom index page`. Первая создаёт каталог `/var/www/lab3` с правами `0755`, вторая копирует [index.html](src/roles/caddy_deploy/files/index.html) в этот каталог с правами `0644`. Исходная страница из пакета Caddy сохраняется в `/usr/share/caddy`.

В [шаблоне Caddyfile](src/roles/caddy_deploy/templates/Caddyfile.j2) изменён корневой каталог и добавлены заголовки. Ниже приведён фрагмент блока сайта.

```caddyfile
root * /var/www/lab3
file_server

header {
    X-Lab "lab3"
    X-Content-Type-Options "nosniff"
}
```

После редактирования роль применена повторно.

```bash
ansible-playbook --syntax-check caddy_deploy.yml
ansible-playbook caddy_deploy.yml -b -K
```

![Развёртывание собственной страницы](screenshots/13-custom-deploy.png)

### 6.2. Проверка результата

Для проверки заголовков и содержимого страницы используются два запроса.

```bash
curl --cacert ~/lab3-root.crt -I https://localhost/
curl --cacert ~/lab3-root.crt -fsS https://localhost/ | grep -F 'Deployed with Ansible'
```

Заголовок `X-Lab: lab3` позволяет отличить настроенный ответ от стандартного. Параметр `X-Content-Type-Options: nosniff` предписывает браузеру учитывать объявленный тип содержимого при загрузке скриптов и стилей. Второй запрос проверяет тело ответа по строке, присутствующей в собственной странице.

![Заголовки и проверка HTML](screenshots/14-headers.png)

В Firefox на виртуальной машине по адресу `https://localhost/` открылась страница с обозначением **LAB 03**, приветствием **Hello, world!** и текстом **Deployed with Ansible. Served by Caddy.** В адресной строке виден закрытый замок. Таким образом, после замены корневого каталога доступ по HTTPS сохранился.

![Собственная страница Caddy в Firefox](screenshots/15-custom-site.png)

## Вывод

Ansible позволил объединить работу с файлом в один плейбук и проверить каждый этап по фактически прочитанным данным. Изменение строки и последующее отсутствие файла подтвердили выполнение задания 1.

Для задания 2а роль Caddy дополнена публикацией HTML-страницы и настройкой двух HTTP-заголовков. В результате веб-сервер отдаёт собственную страницу по HTTPS. Переход с HTTP сопровождается кодом 308, а журнал доступа фиксирует метод, путь и статус запроса. Сертификат выпущен локальным центром Caddy для учебной виртуальной машины.