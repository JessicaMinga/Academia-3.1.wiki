#Proceso de Modelado Django
___
### Tecnologías a Usar
*  Django
*  Postgres 
*  Librería  psycopg2
*  Librería virtualenv

***
###Instalación de las Librerías y Programas a usar
    * Instalación postgres

       `sudo apt-get install postgresql`
    
    *  Instalación de Python

       `sudo apt-get install python-dev`

       `sudo apt-get install python-setuptools`

       `sudo apt-get install postgresql-server-dev-9.x`  
      Donde x puede cambiar dependiendo la versión instalada
       
   * Instalación de Virtualenv para la creación de entornos virtuales en Python.

       `sudo easy_install virtualenv`

       `sudo pip install virtualenv`
       
        Creación de un entorno virtual, donde direccionCarpeta representa la carpeta
        en la que se creara el entorno, y nombreEntorno representa el nombre que se 
        le da al entorno a crear.
           
         `virtualenv /direccionCarpeta/nombreEntorno`

   * Instalación de la Librerías:     para su instalación se recomienda nunca instalarlas con sudo es decir superusuario

         `pip install psycopg2`   Librería de postgres para python

         `pip install django==1.8`      Instalación del framework web para trabajar en python


***
###Tarea que realizamos para el proceso de modelado en Django.

1. Ingresamos a postgres como superUsuario con el sudo:

     `sudo -i -u postgres` 
     `psql`

![](https://github.com/JessicaMinga/Academia-3.1/blob/master/15050121_1180392135373505_1488604987_n.png)

2. Creamos una base de datos con nuestro usuario (en caso de no tener se lo 
   puede crear con la primera sentencia)

    `create user jcminga password='contraseña';`

    `psql -h localhost -U jcminga transporte_ec;`  creamos la base transporte_ec  


3. Salimos de postgres con `\q` y con `exit` y con el uso de `cd /dieccion` se debe 
  ingresar a la dirección donde esta el archivo sql e importar la base sql con la
  siguiente sentencia:

     `psql -U jcminga -W -h localhost transito_ec<base-respaldo.sql`   

     respaldo.sql tiene datos que copiaremos a nuestra base anteriormente creada

4. Luego ingresamos a un entorno ya antes creado, con la siguiente sentencia:

     `source /home/jessica/MisEntornos/entorno1/bin/activate`

5. Activado el entorno nos dirigimos a la dirección donde se va a crear el proyecto
  y ejecutamos la siguiente sentencia:

     `django-admin.py startproject transito_ec`   (creamos proyecto en DJango) 
     
      Captura del la creación en la dirección

   Nos dirigimos dentro del proyecto creado en entorno1 y configuramos toda la base 
   cambiando en el settings.py con los siguientes datos(De acuerdo a la base a datos creados anteriormente) :
   

6. Luego para generar el modelo de la base de datos usamos la siguiente sentencia:
   
      `python manage.py inspectdb > mimodelo.py` (donde mimodelo.py sera un nombre asignado)


7. Luego ejecutamos la siguiente sentencia para migrar los datos a nuestra base 

      `python manage.py migrate`

8. Continuamos creando la aplicación con la siguiente sentencia.

      `python manage.py startapp autos`   aplicación con el nombre autos

9. crear el modelado de la nueva aplicación (para ello copiamos las sentencias de mimodelo.py del proyecto a models.py de la aplicación sin las lineas del from.

6. Luego procedemos a agregar el nombre de la app en el settings.py  del poryecto en la parte de INSTALLED_APPS = ( ponemos nombre de nuestra aplicación 'autos' 

7. Luego creamos el modelo en la aplicación autos con la siguiente sentencia:

     `python manage.py makemigrations autos` (vamos a crear los modelos para la aplicación autos)

8. Actualizamos los cambios realizados con:
   
    ` python manage.py migrate`

9. python manage.py shell (se puede hacer ya las pruebas en el shell) (opcional)

10. Luego vamos a crear el usuario y contraseña para ingresar a la aplicación que hemos
   hecho con modelado mediante la sentencia:

     `python manage.py createsuperuser`

11. Ejecutamos la sentencia para levantar nuestro servidor

     `python manage.py runserver`

    En el navegador agregamos `/admin`  como se muestra a continuación 
    http://127.0.0.1:8000/admin) corremos la aplicación 

12. Luego para que podamos disponer de los datos vamos a agregar a las clases en el admin.py
   que se encuentra dentro de la aplicación autos lo siguiente.
   
  
from autos.models import *
admin.site.register(Clasevehiculo)
admin.site.register(Combustibles)
admin.site.register(Provincias)
admin.site.register(Tipovehiculo)
admin.site.register(Vehiculos)
Guardamos los cambios 

13. Luego levantamos nuevamente el servicio
   
       `python manage.py runserver`

Y procedemos a modificar en models.py de la aplicación, agregando un def para presentar los valores que se encuentras dentro de cada base de datos así:

def __unicode__ (self):
	return "%s - %s - %s"% (self.placa, self.modelo, self.idtipov.nombretipov)

***

