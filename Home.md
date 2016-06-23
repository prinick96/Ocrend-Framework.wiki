## Introducción
### ¿Qué es Ocrend Framework?

Es un framework sencillo que utiliza la arquitectura MVC como base de su aplicación en el desarrollo web, adicionalmente pretende acelerar el proceso de desarrollo con unas cuantas herramientas. La forma de programar con Ocrend Framework es muy fácil de aprender, en cuestión de 10 minutos ya se comprende el concepto y la intención de la arquitectura forzada por el framework, inclusive para aquellos que jamás han programado utilizando MVC.

### ¿Por qué utilizarlo?

* No requiere manejo de una shell (aunque existe la posibilidad con un pequeño programa escrito en python)
* Es pequeño y de muy fácil aprendizaje
* Es eficiente y seguro
* Fomenta la creación de código limpio, comentado, bien estructurado y eficiente
* Se configura en 2 minutos y se puede empezar a desarrollar con el
* No estás interesado en librerías gigantes como PEAR
* No estás interesado en aprender un framework gigante commo Symfony, Laravel o ZendFramework
* No necesitas gestionar rutas usando namespaces o requires/includes, el framework lo hace por tí
* Incluye Slim framework 3 en sus dependencias, para manejo de API REST correctamente configurado
* Soporte de múltiples bases de datos con distintos motores **simultáneas** usando PDO
  * MySQL 5.1+ 
  * Oracle 
  * PostgreSQL
  * MS SQL
  * SQLite
  * CUBRID 
  * Interbase/Firebid
  * ODBC

## Requisitos

Para colocar el framework en producción se requiere un VPS, Dedicado o Hosting que cumpla las siguientes características:

* PHP 7
* APACHE 2
* MySQL 5
* Python 2 para utilizar el generador de código (no necesario para el funcionamiento del framework)

Adicionalmente, el motor de plantillas **twig** permite realizar una extensión en C++ para PHP 7, si se desea realizar esta configuración lo ideal sería consultar el manual oficial de Zend para instalar extensiones de PHP 7 hechas en C++.