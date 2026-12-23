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
1. Создаем requirements.yml и скачаем роль ClickHouse
   <img width="1061" height="647" alt="image" src="https://github.com/user-attachments/assets/be014b9e-ff8b-4a93-898f-ac7e10853400" />
2. Устанавливаем роль:
ansible-galaxy install -r requirements.yml -p roles
   
<img width="1305" height="329" alt="image" src="https://github.com/user-attachments/assets/ce90506c-fac3-4c27-a53c-4d598d51fd33" />

3. Создайте два пустых публичных репозитория в любом своём проекте: vector-role и lighthouse-role.
<img width="1208" height="445" alt="image" src="https://github.com/user-attachments/assets/ce085f88-606f-4c0d-a759-6604fbff07f7" />

-- 3.  Создаем requirements.yml и далее загрузка роли clickhouse.  Создаем рабочую директорию для playbook:

-- Создаем файл requirements.yml
-- Загружаем роль:


-- ansible-galaxy install -r requirements.yml -p roles




