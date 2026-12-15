# Самостоятельная работа 3: Написание файла `inventory.ini`

Проект содержит конфигурацию инвентаризации Ansible для управления группой веб-серверов (`staging` и `production`) и локальной машиной (`localhost`).

## Структура проекта

* `inventory.ini` — файл инвентаризации с описанием хостов, алиасов, параметров подключения и логических групп.

## Описание инвентаризации

В файле `inventory.ini` настроены следующие сущности:
* **`localhost`** — локальный узел с типом подключения `local` (находится в группе `ungrouped`).
* **`staging`** — тестовое окружение, включает сервер `web1`.
* **`production`** — боевое окружение, включает сервер `web2`.
* **`webservers`** — родительская группа (`[webservers:children]`), объединяющая `staging` и `production`.

Параметры подключения (`ansible_host` и `ansible_user`) заданы непосредственно в файле инвентаризации, что позволяет запускать команды без указания IP-адресов и флага `-u`.

## Команды для проверки

### 1. Просмотр графа групп и хостов
```bash
ansible-inventory -i inventory.ini --graph
```

### 2. Проверка доступности всех веб-серверов
```bash
ansible webservers -i inventory.ini -m ping
```

### 3. Проверка только тестового окружения (`staging`)
```bash
ansible staging -i inventory.ini -m ping
```

### 4. Проверка с ограничением на конкретный хост (`web2`)
```bash
ansible webservers -i inventory.ini -m ping --limit web2
```

### 5. Проверка локального подключения
```bash
ansible localhost -i inventory.ini -m ping
```
