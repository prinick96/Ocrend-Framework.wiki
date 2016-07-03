## Firewall

El firewall es una protección de entrada de datos para ataques comunes en aplicaciones web, tales como ataques xss, dos o union sql.


Por defecto viene activado, el framework tiene una carga adicional de aproximadamente **110Kb reales de memoria RAM** consumida por cada usuario que acceda al sitio web.

Para desactivarlo solo tenemos que ir a **./core/config.php**
```php
# Activación del Firewall
define('FIREWALL', false); # Y establecemos en false.
```

Ofrece una protección estricta sobre el paso de valores a través de variables **GET**, por ejemplo, para activar una acción del framework simplemente escribir en la URL.
```
http://url.com/?variable=*insert
```
Este comportamiento también surge efecto en las conexiones GET que se realizan con la API REST, si en algún punto de nuestra aplicación tenemos una conexión a través de ajax mediante el método GET, cualquier información será analizada por el firewall y si detecta algún posible caracter peligroso detendrá la ejecución y enviará un mensaje.


Además del resultado desplegado en el navegador, en el root del sistema se crea un archivo llamado **__logs__.txt** con un historial de registros para estos ataques / posibles ataques obteniendo información acerca del ente que los provocó.


Adicional a esto, ciertas configuraciones en el firewall permiten manda un correo electrónico de alerta a un email especificado en las configuraciones cada vez que se detecte un ataque y se añada una nueva linea al historial de logs.

### Configuración

```php
const FCONF = array(
    'WEBMASTER_EMAIL' => 'test@ocrend.com', # Email a donde se envían las alertas en caso de aprobar PUSH_MAIL
    'PUSH_MAIL' => false, # Si se coloca como TRUE, cada alerta mandará un email a test@ocrend.com
    'LOG_FILE' => '__logs__', # Nombre del archivo que se genera para los logs
    'PROTECTION_UNSET_GLOBALS' => true, 
    'PROTECTION_RANGE_IP_DENY' => true, 
    'PROTECTION_RANGE_IP_SPAM' => true,
    'PROTECTION_URL' => true,
    'PROTECTION_REQUEST_SERVER' => true,
    'PROTECTION_BOTS' => true,
    'PROTECTION_REQUEST_METHOD' => true,
    'PROTECTION_DOS' => true,
    'PROTECTION_UNION_SQL' => true,
    'PROTECTION_CLICK_ATTACK' => true,
    'PROTECTION_XSS_ATTACK' => true,
    'PROTECTION_COOKIES' => true,
    'PROTECTION_POST' => true,
    'PROTECTION_GET' => true,
    'PROTECTION_SERVER_OVH' => true,
    'PROTECTION_SERVER_KIMSUFI' => true,
    'PROTECTION_SERVER_DEDIBOX' => true,
    'PROTECTION_SERVER_DIGICUBE' => true,
    'PROTECTION_SERVER_OVH_BY_IP' => true,
    'PROTECTION_SERVER_KIMSUFI_BY_IP' => true,
    'PROTECTION_SERVER_DEDIBOX_BY_IP' => true,
    'PROTECTION_SERVER_DIGICUBE_BY_IP' => true
   );
```
**Si se detecta un ataque y se configura el envío de un email, se utiliza la función mail() de PHP, por lo que si esto sucede desde un servidor que no tenga configurada la salida de emails no se enviará nunca**

[Capítulo Anterior](https://github.com/prinick96/Ocrend-Framework/wiki/Funciones) - [Siguiente Capítulo](https://github.com/prinick96/Ocrend-Framework/wiki/Debug)