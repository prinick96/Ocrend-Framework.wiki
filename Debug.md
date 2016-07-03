## Debug

El debug es una herramienta de depuración para estar al tanto de la información que manejamos al desarrollar. Por defecto, viene desactivado pero podemos activarlo desde el fichero **./core/config.php**
```php
# Activación del DEBUG, solo para desarrollo
define('DEBUG', false); # Colocar como true para activarlo
```

Ofrece información acerca de:
* Archivo ejecutando actualmente.
* Versión de PHP
* Controlador ejecutando actualmente.
* Variables de sesión existentes
* Variables **$_POST** enviadas
* Variables **$_GET** enviadas (Las URL amigables no se envían por GET)
* Variables **$_FILES** enviadas
* Querys cargadas en la página
* Host al que se intenta conectar con la base de datos
* Base de datos a la que se intenta conectar por defecto
* Estado del firewall
* Tiempo de ejecución de cada página
* Memoria RAM consumida por cada usuario en el servidor

Los últimos dos, no toman en cuenta la el peso del Debug.


Adicional a esto, cuando el modo debug está activo, todas las peticiones AJAX revelan en la consola de JavaScript (**F12**) el contenido recibido. Es ideal para detectar errores en PHP desde la consola de javascript cuando usamos AJAX.


Con el debug activo, probar iniciar sesión para ver la muestra del json recibido por Login.php

[Capítulo Anterior](https://github.com/prinick96/Ocrend-Framework/wiki/Firewall) - [Siguiente Capítulo](https://github.com/prinick96/Ocrend-Framework/wiki/Vistas)