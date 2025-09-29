# hello_django
Django hello world example

## Guide:

https://code.visualstudio.com/docs/python/tutorial-django

## Steps:

The following steps assume you have python installed on your machine and VSC has already created a venv using that python.

- Type ctrl+shift+p

- Type terminal - create new terminal (this will activate venv)

- pip install django (or python -m pip install django)

- python -m django --version 

- django-admin startproject web_project .

- python manage.py migrate

- python manage.py runserver (to run the django server)

- Type ctrl+c to stop the server

- python manage.py startapp hello

- python manage.py makemigrations

- python manage.py migrate

- pip freeze > requirements.txt (will create the requirements.txt file in the project folder)







