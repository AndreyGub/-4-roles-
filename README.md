# -4-roles- 
### Домашнее задание к занятию 4 «Работа с roles» Губайдуллин Андрей Фраритович

Ваша цель — разбить ваш playbook на отдельные roles.
Задача — сделать roles для ClickHouse, Vector и LightHouse и написать playbook для использования этих ролей.
Ожидаемый результат — существуют три ваших репозитория: два с roles и один с playbook.
Что нужно сделать

1.	Создайте в старой версии playbook файл requirements.yml и заполните его содержимым:
2.	---
3.	  - src: git@github.com:AlexeySetevoi/ansible-clickhouse.git
4.	    scm: git
5.	    version: "1.13"
    name: clickhouse 
6.	При помощи ansible-galaxy скачайте себе эту роль.
7.	Создайте новый каталог с ролью при помощи ansible-galaxy role init vector-role.
8.	На основе tasks из старого playbook заполните новую role. Разнесите переменные между vars и default.
9.	Перенести нужные шаблоны конфигов в templates.
10.	Опишите в README.md обе роли и их параметры. Пример качественной документации ansible role по ссылке.
11.	Повторите шаги 3–6 для LightHouse. Помните, что одна роль должна настраивать один продукт.
12.	Выложите все roles в репозитории. Проставьте теги, используя семантическую нумерацию. Добавьте roles в requirements.yml в playbook.
13.	Переработайте playbook на использование roles. Не забудьте про зависимости LightHouse и возможности совмещения roles с tasks.
14.	Выложите playbook в репозиторий.
15.	В ответе дайте ссылки на оба репозитория с roles и одну ссылку на репозиторий с playbook.
________________________________________
Как оформить решение задания
Выполненное домашнее задание пришлите в виде ссылки на .md-файл в вашем репозитории.


 
### Ответ:  
0. Создайте два пустых публичных репозитория в любом своём проекте: vector-role и lighthouse-role.
<img width="1208" height="445" alt="image" src="https://github.com/user-attachments/assets/ce085f88-606f-4c0d-a759-6604fbff07f7" />



1. Создаем requirements.yml и скачаем роль ClickHouse
   <img width="1061" height="647" alt="image" src="https://github.com/user-attachments/assets/be014b9e-ff8b-4a93-898f-ac7e10853400" />
2. Устанавливаем роль:
ansible-galaxy install -r requirements.yml -p roles
   
<img width="1310" height="479" alt="image" src="https://github.com/user-attachments/assets/f1fd0630-751c-43e7-b12e-d3e50ee296e0" />


3. Создаем и наполняем роль vector-role:
   <img width="1001" height="85" alt="image" src="https://github.com/user-attachments/assets/6b1377fe-5726-40c8-b8d2-aef35bbcf49b" />

4. Заполняем роль vector-role задачами из старого playbook и разнесиим переменные между vars и defaults
 -- vector-role/tasks/main.yml — переносим сюда задачи установки и настройки Vector
<img width="1233" height="602" alt="image" src="https://github.com/user-attachments/assets/f9022f32-ec1b-47e3-94c7-a8f916aed8ed" />

-- далее сюда vector-role/handlers/main.yml

<img width="1202" height="558" alt="image" src="https://github.com/user-attachments/assets/7d01b79e-51d9-4af7-873c-4c57493011e3" />

-- далее vector-role/defaults/main.yml — это у нас переменные, которые юзверь может переопределить

  <img width="1286" height="593" alt="image" src="https://github.com/user-attachments/assets/83095dc7-e00e-4f18-a2af-01134c82afe6" />

-- vector-role/vars/main.yml — внутренние роли не переопределяются юзвером

<img width="1255" height="552" alt="image" src="https://github.com/user-attachments/assets/e19d21a2-afbe-4349-b35d-e1abba56e7fe" />

получается так.. разделения: в defaults — то, что может менять юзер роли (vector_version, vector_config, пути), а в vars — внутренние системные значения (vector_service_name, vector_config_path, URL).

5. Переносим шаблоны конфигов в templates

-- Создаем vector-role/templates/vector.yaml.j2
  <img width="1204" height="473" alt="image" src="https://github.com/user-attachments/assets/d53130a1-8f35-40f9-bbe4-e40d36c17dd6" />

6. двее роли и их параметры

Ansible роль для установки и настройки Vector.

 какие требования
- RedHat/CentOS (yum)
- Права root (`become: true`)

какие переменные
 -  vector_versio 0.45.0  Версия Vector 
 -  vector_config_dir /etc/vector Каталог конфигурации
 -  vector_service_state  started  Состояние сервиса 
 -  vector_service_enabled  true  Автозапуск сервиса 
 -  vector_config это в defaults/main.yml  конфиг Vector
   
---

 пример использования

 yaml
- hosts: vector
-  become: true
 - roles:
    - vector-rle

 7. Нужно повторить шаги 3–6 для lighthouse-role

<img width="1001" height="97" alt="image" src="https://github.com/user-attachments/assets/0ff5efb8-1be2-41b4-8237-54a7f29fae3a" />

- lighthouse-role/tasks/main.yml — один LightHouse + веб-серверак
 <img width="1111" height="562" alt="image" src="https://github.com/user-attachments/assets/fa6f8f1e-590e-4d81-b17b-3d1a4347a5c6" />

- далее lighthouse-role/handlers/main.yml

  <img width="1183" height="481" alt="image" src="https://github.com/user-attachments/assets/f5fe1729-136d-40f4-a074-9c5543f740f7" />



- далее lighthouse-role/defaults/main.yml

  <img width="1169" height="406" alt="image" src="https://github.com/user-attachments/assets/6639ec11-0647-4b76-a228-f8b6ca27b0f5" />

- lighthouse-role/vars/main.yml

  <img width="1195" height="527" alt="image" src="https://github.com/user-attachments/assets/2c376d95-9604-4220-be98-66b43832eae7" />

- потом создаем lighthouse-role/templates/lighthouse.conf.j2

  <img width="1172" height="505" alt="image" src="https://github.com/user-attachments/assets/8be9bfef-566f-4365-9ac2-50cb00274f05" />



8. Выложим роли в репозитории, проставим теги, добавиме в requirements.yml

   
<img width="1060" height="559" alt="image" src="https://github.com/user-attachments/assets/0887c966-0eff-43a1-8a05-86c651888345" />


- Устанавливаем роли
  
  <img width="1103" height="297" alt="image" src="https://github.com/user-attachments/assets/e073bb6b-4f96-45b7-b2b1-5d3dc87bee67" />

  
