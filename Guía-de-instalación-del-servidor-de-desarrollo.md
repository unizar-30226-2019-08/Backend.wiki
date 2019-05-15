# Guía de instalación del servidor de desarrollo de Django
## Instalación de Python y dependencias necesarias
Primero ejecutar el siguiente comando para instalar las librerías GDAL necesarias:

`sudo apt-get install binutils libproj-dev gdal-bin`

Tras esto, instalar los paquetes de Python 3 y PIP 3:

`sudo apt-get install python3-pip python3-dev`

Instalar ahora los paquetes necesarios para la base de datos PostgreSQL:

`sudo apt-get install libpq-dev postgresql postgresql-contrib`

A continuación, utilizando PIP 3, instalar los siguientes paquetes Python, en el orden que se indica:

* pip3 install django
* pip3 install djangorestframework
* pip3 install python-dateutil
* pip3 install pyrebase
* pip3 install geopy
* pip3 install geoip2
* pip3 install psycopg2
* pip3 install psycopg2-binary
* pip3 install django-environ

Para finalizar, descargar este repositorio, entrar en la carpeta bookalobackend, y ejecutar los siguientes comandos en orden:

`python3 manage.py makemigrations`

`python3 manage.py migrate`

`python3 manage.py runserver 0.0.0.0:80`


Con esto se pondrá en ejecución el servidor de desarrollo en la IP 'localhost:8080'