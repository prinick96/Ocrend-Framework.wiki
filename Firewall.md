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

Adicionalmente, abajo de este arreglo se encuentra otro de **mucha importancia**, es la lista de **IP's restringidas**
```php
const IPLIST = array(
    # Si los dos primeros dígitos de tu IP, coinciden con alguno de estos, elimínalo.
    'SERVER_OVH_BY_IP' => ['87.98','91.121','94.23','213.186','213.251'],
    'DEDIBOX_BY_IP' => '88.191',
    'DIGICUBE_BY_IP' => '95.130',
    # Si el primer dígito de tu IP, coinciden con alguno de estos, elimínalo.
    'RANGE_IP_DENY' => ['0', '1', '2', '5', '10', '14', '23', '27', '31', '36', '37', '39', '42', '46',
    '49', '50', '100', '101', '102', '103', '104', '105', '106', '107', '114', '172', '176', '177', '179',
    '181', '185', '192', '223', '224'],
    'RANGE_IP_SPAM' => ['24', '186', '189', '190', '200', '201', '202', '209', '212', '213', '217', '222']
  );
```
Al momento de subirlo a nuestro servidor, si vemos algún mensaje similar a 
```
Protection SPAM IPs active, this IP range is not allowed.
```
O algo como
```
Protection died IPs active, this IP range is not allowed.
```
Simplemente debemos fijarnos en la IP de nuestro servidor, para saber eso generalmente podemos verlo desde un CPanel o como otra opción, haciendo ping:
```
ping -a miservidor.com
```
Entonces nos tenemos que fijar en el prefijo del IP, si ésta entra de la lista de IP's protegidas, sólo hay que eliminarla.


Ejemplo: **24.124.16.1**, el **24** se encuentra en
```php
'RANGE_IP_SPAM' => ['24', '186', '189', '190', '200', '201', '202', '209', '212', '213', '217', '222']
```
Solo debemos quitarlo:
```php
'RANGE_IP_SPAM' => ['186', '189', '190', '200', '201', '202', '209', '212', '213', '217', '222']
```

En caso de que aún no se reconozca la IP o no sepamos por alguna razón cual es, con colocar como **false**
```php
 'PROTECTION_RANGE_IP_DENY' => false, 
 'PROTECTION_RANGE_IP_SPAM' => false,
```

[Capítulo Anterior](https://github.com/prinick96/Ocrend-Framework/wiki/Funciones) - [Siguiente Capítulo](https://github.com/prinick96/Ocrend-Framework/wiki/Debug)