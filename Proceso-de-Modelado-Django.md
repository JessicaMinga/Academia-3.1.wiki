#Proceso de Modelado Django
### Tecnologías a Usar
*  Django
*  Postgres 
*  libreria  psycopg2
*  libreria virtualenv

1. Ingresamos a postgres
´´´ bash
sudo -i -u postgres
psql
´´´
2. Creamos una base de datos con usuario(en caso de no tener crear con la primera sentencia)
´´´ bash
create user jcminga password='contraseña';
psql -h localhost -U jcminga transporte_ec;
´´´

Desarrollo:
Nota: Se debe tomanr en cuenta que debe ser creado dentro de un entorno virtual  
Una vez creado el proyecto los comandos deben  ejecutarse dentro  del mismo
La base de datos debe ser creada previamente o si ya la tiene  verificar ninguna relación anterior
captura 1 base de datos
1. Vamos a crear el proyecto en Django con el siguiente comando:
django-admin.py startproject miproyecto   (creamos proyecto en DJango) 

captura 2 django

Vamos a ir dentro del proyecto

2. configurar toda la base ....         (De acuerdo a la base a datos creada anteriorme, vamos a llenar en el settings.py del proyecto creado en la parte de:
  'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',  // linea  para postgres
        'NAME': 'transito_ec', / nombre base
	'USER':'lis',           / nombre usuario base
	'PASSWORD':'lkleiva',   /contraseña  base
	'HOST':'127.0.0.1',   
	'PORT':'5432',
    }  
con ello vamos a crear ahora si genererar el modelo de la base de datos agregada para ello utilizamos el sigueinte comando
python manage.py inspectdb > mimodelo.py
mimodelo.py sera el nombre que nosotros pongamos 
3. python manage.py migrate  /migramos 
4. python manage.py startapp colegio (creamos aplicacion)
5. crear el modelado de la nueva aplicación (pasar lo de mimodelo.py a models.py de la aplicación sin los from lineas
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
