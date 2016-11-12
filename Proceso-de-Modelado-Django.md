#Proceso de Modelado Django
___
### Tecnologías a Usar
*  Django
*  Postgres 
*  Librería  psycopg2
*  Librería virtualenv

***

1. Ingresamos a postgres

     `sudo -i -u postgres`

     `psql`

2. Creamos una base de datos con usuario(en caso de no tener crear con la primera sentencia)

`create user jcminga password='contraseña';`
`psql -h localhost -U jcminga transporte_ec;`

3. Fuera del postgres en la consola se debe ingresar a la direccion donde esta el archivo sql e importar la base sql con la siguiente sentencia
`psql -U jcminga -W -h localhost transito_ec<base-respaldo.sql`
4.Luego ingresamos a el entorno con la siguiente sentencia
`source /home/jessica/MisEntornos/entorno1/bin/activate`
5. Activado el entorno nos dirigimos a la direccion donde se va a crear el proyecto y procedemos a crear el proyecto
`django-admin.py startproject miproyecto`   (creamos proyecto en DJango) 
Nos dirijimos dentro del proyecto creado en entorno1 y configuramos toda la base cambiando en el settings.py con los siguientes datos(De acuerdo a la base a datos creada anteriorme) :
captura
6. Para generar el modelo de la base de datos vamos usamos la siguiente sentencia:
`python manage.py inspectdb > mimodelo.py` (donde mimodelo.py sera un nombre asignado)
7. Para migrar los datos a nuestra base usamos la sentencia
`python manage.py migrate`
8. Continuamos creando la aplicacion con la siguiente sentencia.
`python manage.py startapp colegio`
9. crear el modelado de la nueva aplicación (pasar lo de mimodelo.py a models.py de la aplicación sin los from lineas
6. agregar la app en el settings.py  del poryecto en la parte de INSTALLED_APPS = ( ponemos nombre de nuestra aplicacion 'autos' 
7. python manage.py makemigrations nombreaplicacion (vamos a crear los modelos para la aplicacion autos)
8. python manage.py migrate  (y actualizamos)

9. python manage.py shell (se puede hacer ya las pruebas en el shell) (opcional)
10. python manage.py createsuperuser   vamos a crear el usuario y contraeña para ingresar a la aplicación que hemos hecho con modelado
11. python manage.py runserver   (en el navegador http://127.0.0.1:8000/admin) corremos la aplicacion y vamos a abrir el enlace
12. agregar las clases en el admin
Vamos dentro de la aplicacion vamos a admin y copiamos los modelos:asi
from autos.models import *
admin.site.register(Clasevehiculo)
admin.site.register(Combustibles)
admin.site.register(Provincias)
admin.site.register(Tipovehiculo)
admin.site.register(Vehiculos)
13. python manage.py runserver 
vamos a modificar en models.py de la aplicacion  con def para presentar los valores que se encuentras dentro de cada base de datos asi:
def __unicode__ (self):
	return "%s - %s - %s"% (self.placa, self.modelo, self.idtipov.nombretipov)

***

***
