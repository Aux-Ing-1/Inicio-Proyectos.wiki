# Admin de Django

Django viene con una interfaz de administración que permite gestionar la base de datos visualmente. Esto es muy útil cuando están construyendo su aplicación y aún no tienen implementada la creación de elementos. De esta forma, pueden crear, modificar y borrar directamente sus datos para testear sus interfaces.

![image](https://user-images.githubusercontent.com/22943973/162347670-46e7d087-317b-47b4-a155-cceef7c9b017.png)

Para poder usarla, debes _registrar_ los modelos que quieres que aparezcan en ella. Para esto deben editar el archivo `admin.py` de cada app, y agregar los models que quieran gestionar en el admin.
``` python
from django.contrib import admin
from [nombre_de_app].models import [NombreModelo]

# Register your models here.
admin.site.register([NombreModelo])
```
Pueden hacerlo con todas las apps y modelos que estimen necesario.

Para poder ingresar al admin es necesario tener un usuario con permisos de admin. Ver [[Usuarios/Superuser|Django - Usuarios|Superuser]].

Con este usuario podrán ingresar al admin. Desde ahí pueden crear otros usuarios no-admin para testear su página. El admin automáticamente creará formularios para crear o editar sus datos, guiándose por los tipos de Field y parámetros que usaron para definir cada modelo. También aplicará las validaciones necesarias para mantener la integridad de los datos (e.g. si definieron un field con cierto largo, no les dejará ingresar algo más extenso, o si eliminan un dato que es dependencia de otro como llave primaria, les avisará y también borrará el dato dependiente).

> Recuerden que todo esto es local. Cada persona en su computador tendrá sus propios usuarios y data. Por default esto se guarda en db.sqlite3, archivo que idealmente NO deberían subir al repositorio. [[¿Por qué?|Django - Fixtures (Datos de prueba)]].
