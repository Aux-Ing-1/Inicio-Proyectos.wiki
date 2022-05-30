# Usuarios de Django

Django incluye un sistema de usuarios sencilla que maneja lo necesario para una autenticación simple y segura, permitiendo que nos olvidemos de implementarlo por nuestra cuenta, con todas las implicancias de seguridad que conlleva.

## Clase Auxiliar
[Actividad](https://github.com/Aux-Ing-1/Auxiliar3-Usuarios)

Clases en video:
- [2022-1](https://youtu.be/_x3TeSAXKSk)
- [2021-2](https://youtu.be/oKfXpnCbMCk)

## Usuarios personalizados

[En proceso. Revisar clase en video mientras tanto.]

## Registro - Signup

[En proceso. Revisar clase en video mientras tanto.]

## Iniciar/Cerrar Sesión - Log In/Out

[En proceso. Revisar clase en video mientras tanto.]

## Superuser
Inicialmente, no tendrán una interfaz para crear usuarios, y tampoco podrán acceder al [[admin|Django - Admin]] para poder crearlos, por lo que será necesario crear un superuser usando la consola:
```
python manage.py createsuperuser
```
Les pedirá un username, un correo y una password. Dado que todo esto está local en su computador y no hay riesgo de hackeo, les recomendamos usar algo sencillo como ``user: admin``, ``pass: admin``. El correo puede ser vacío o cualquier cosa, no tiene ninguna utilidad por el momento y no se enviará nada. Es posible que les tire warnings por la seguridad de la contraseña, pero puede hacerse un bypass (saltárselo) de todas formas.

Este usuario por defecto será como un usuario normal de Django, pero con los campos `is_staff=True` y `is_superuser=True`, lo que le dará permisos totales.

Con este usuario pueden acceder al [[admin|Django - Admin]], y desde ahí crear y modificar otros usuarios.