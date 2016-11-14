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
        
    Tanto easy_install y PIP son los gestores de paquetes de Python, 
    que hacen que sea mucho más fácil de instalar y actualizar los 
    paquetes de Python (y dependencias de paquetes)
       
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

   A continuación se creara la base transporte_ec con la sentenca siguiente

    `psql -h localhost -U jcminga transporte_ec;`  

      Ejecucion de la sentencia

     ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/15050337_1180392155373503_1868009465_n.png)

3. Salimos de postgres con `\q` y con `exit` y con el uso de `cd /direccion` se debe 
  ingresar a la dirección donde esta el archivo sql e importar la base sql con la
  siguiente sentencia:

   `psql -U jcminga -W -h localhost transito_ec<base-respaldo.sql`   

     respaldo.sql tiene datos que copiaremos a nuestra base anteriormente creada

     ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/Captura%20de%20pantalla%20de%202016-11-11%2009-00-55.png)

4. Luego ingresamos a un entorno ya antes creado, con la siguiente sentencia:

     `source /home/jessica/MisEntornos/entorno1/bin/activate`
   
     ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/activarentorno.PNG)

5. Activado el entorno nos dirigimos a la dirección donde se va a crear el proyecto
  y ejecutamos la siguiente sentencia:
       
     `django-admin.py startproject transito_ec`   (creamos proyecto en DJango) 
       
      ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/15086428_1180392182040167_223900109_n.png)
    
   Con lo que se creara lo siguiente:
      
      ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/proyectocarpeta.PNG)

   Nos dirigimos dentro del proyecto creado en entorno1 y configuramos toda la base 
   cambiando en el settings.py con los siguientes datos(De acuerdo a la base a datos creados anteriormente) :

     ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/15049673_1180392205373498_1096795980_n.png)   

DATABASES = {

    'default': {

        'ENGINE': 'django.db.backends.postgresql_psycopg2',

        'NAME': 'transitos_ec',

	'USER':'jcminga',

	'PASSWORD':'**********',

	'HOST':'127.0.0.1',

	'PORT':'5432',

    }
}

6. Luego para generar el modelo de la base de datos usamos la siguiente sentencia:
   
      `python manage.py inspectdb > mimodelo.py` (donde mimodelo.py sera un nombre asignado)

      ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/inspect.png)

   Resultado de ejecutar el comando mensionado:
  
      ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/mimodelo.PNG)

      El inspectdb es una herramienta de Django que permite generar el código 
      del modelo leyendo el diseño de las tablas de la base de datos.

7. Luego ejecutamos la siguiente sentencia para migrar los datos a nuestra base 

      `python manage.py migrate`
       
       ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/15086901_1180392188706833_2011718140_n.png)
       El migrate es el encargado de aplicar las migraciones.

8. Continuamos creando la aplicación con la siguiente sentencia.

      `python manage.py startapp autos`   aplicación con el nombre autos
       

      ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/15032594_1180392175373501_329853909_n.png)

9. Crear el modelado de la nueva aplicación (para ello copiamos las sentencias de mimodelo.py del proyecto a models.py de la aplicación sin las lineas del from.

      ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/Captura%20de%20pantalla%20de%202016-11-13%2021-55-34.png)

6. Luego procedemos a agregar el nombre de la app en el settings.py  del poryecto en la parte de INSTALLED_APPS = ( ponemos nombre de nuestra aplicación 'autos' 
      ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/Captura%20de%20pantalla%20de%202016-11-13%2021-57-38.png)
7. Luego creamos el modelo en la aplicación autos con la siguiente sentencia:

     `python manage.py makemigrations autos` (vamos a crear los modelos para la aplicación autos)

       ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/15033819_1180392218706830_643124610_n.png)
      El makemigrations es el responsable de la creación de nuevas migraciones a 
      partir de los cambios que ha realizado en sus modelos.

8. Actualizamos los cambios realizados con:
   
    ` python manage.py migrate`
    
    El  makemigrations Es responsable para el envasado de seguridad de los cambios en el modelo 
    de migración en archivos individuales - análogas a la cometa - y migratees responsable de 
    aplicar aquellos a su base de datos.

9. python manage.py shell (se puede hacer ya las pruebas en el shell) (opcional)

10. Luego vamos a crear el usuario y contraseña para ingresar a la aplicación que hemos
   hecho con modelado mediante la sentencia:

     `python manage.py createsuperuser`

      ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/15032573_1180392142040171_621552769_n.png)

11. Ejecutamos la sentencia para levantar nuestro servidor

     `python manage.py runserver`

     ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/15033550_1180392198706832_1612918762_n.png)

    En el navegador agregamos `/admin`  como se muestra a continuación 
    http://127.0.0.1:8000/admin) corremos la aplicación 

12. Luego para que podamos disponer de los datos vamos a agregar a las clases en el admin.py
   que se encuentra dentro de la aplicación autos lo siguiente.
   
    ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/15057990_1180392128706839_1708689045_n.png)

13. Luego levantamos nuevamente el servicio
   
       `python manage.py runserver`
       
        El runserver inicia un servidor web de desarrollo de peso ligero en la máquina local.

Y procedemos a modificar en models.py de la aplicación, agregando un def para presentar los valores que se encuentras dentro de cada base de datos así:

    ![](https://github.com/JessicaMinga/Academia-3.1/blob/master/Captura%20de%20pantalla%20de%202016-11-13%2022-03-10.png)

***

