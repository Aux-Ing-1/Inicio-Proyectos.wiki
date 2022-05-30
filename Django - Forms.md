# Django Forms

Django incluye una forma sencilla de crear automáticamente formularios adaptados a los modelos de datos. Estos generarán campos de input acorde a la definición de los fields de cada modelo, y harán las validaciones necesarias para asegurar la integridad de la data.

## Clase Auxiliar
[Actividad](https://github.com/Aux-Ing-1/Auxiliar2-Django)

Clases en video:
- [2022-1](https://youtu.be/13ZAeLkVCLs)
- [2021-2](https://youtu.be/DcnLKSsreaA)

## Validación
[En proceso. Revisar clase en video mientras tanto.]

## Estilos
[En proceso. Revisar clase en video mientras tanto.]

## JavaScript
Es posible manejar programáticamente tanto los formularios simples como los Django Forms usando JavaScript. Esto se puede lograr tanto controlando los formularios como enviando directamente una request personalizada con cualquier información.

Esto se explica más detalladamente en el [ejemplo de requests con JavaScript](https://github.com/Aux-Ing-1/Inicio-Proyectos/tree/main/ejemplos/js_requests).

## Token CSRF
Probablemente en tus formularios has visto que se debe incluir esta línea para que funcione:
``` Django
{% csrf_token %}
```
Esta simple instrucción nos protege de un ataque llamado Cross-Site Request Forgery.

El Cross-Site Request Forgery o CSRF es un tipo de ataque en el que la parte atacante genera requests hacia tu sitio desde otro sitio, pudiendo hacer que un/a usuario/a genere acciones indeseadas. Por ejemplo:
- Usuario inicia sesión normalmente en nuestro sitio.
- El browser guarda localmente una cookie con un token de sesión. Esta sesión se enviará al servidor en cada request para que sepa cuál usuario está solicitando la página.
- Luego, en otro sitio fuera de nuestro control, un atacante incluye un botón que genera una request a nuestro servidor para cambiar el e-mail del usuario por uno suyo.
- Si el usuario hace click y genera la request, el browser detectará que está intentando acceder a nuestro sitio y automáticamente agregará la cookie de sesión que tenía guardada para identificarse, ya que no tiene cómo saber que la solicitud se generó desde otro sitio.
- Como la request incluye la sesión correcta, el servidor la acepta y aplica los cambios.
- Así, usando engañosamente la sesión guardada, el atacante puede cambiar el e-mail del usuario desde su propio sitio (Cross-Site Request).

Para evitar esto, cada vez que cargamos una página, Django envía al cliente un token llamado CSRF Token, generado aleatoriamente. Luego, cualquier request que se solicite requerirá que se envíe este mismo token de vuelta, además del token de sesión. De esta forma, se asegura que todas las requests vengan desde el propio sitio y no uno ajeno. Así, se dificulta enormemente que un ataque consiga la sesión y además el token CSRF de un/a usuario/a, dando mayor seguridad de que todas las requests vendrán desde nuestro propio sitio.

Dado todo esto, cada vez que enviamos un form o request es necesario incluir este token. De hecho, al usar `{% csrf_token %}` dentro de un `<form>` en nuestro template, lo que el template hace es agregar un input invisible con `name="csrfmiddlewaretoken"` y `value=<nuestro-token>`, para que se envíe junto con el form, similar a como se muestra en [el ejemplo](https://github.com/Aux-Ing-1/Inicio-Proyectos/tree/main/ejemplos/js_requests).