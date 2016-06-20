## Controladores

### Lanzador, moverse entre páginas
En Ocrend Framework, los controladores son la forma de crear nuevas "páginas" a las cuales se podrá acceder desde la URL.
```
  http://url.com/?view=controlador
```

Si hacemos eso, probablemente caemos en una página de **404** personalizada, sin embargo al colocar **?view=home** veremos la página principal, vamos a comprender esta llamada a los controladores.


Existe un lanzador que se encarga de accionar el controlador que se solicita por la URL a través de la variable **$_GET['view']**, el archivo **index.php** es el lanzador.
```php
if(isset($_GET['view'])) {
  $Controller = strtolower($_GET['view']) . 'Controller';
  if(!is_readable('core/controllers/' . $Controller . '.php')) {
    $Controller = 'errorController';
  }
} else {
  $Controller = 'homeController';
}

require('core/controllers/' . $Controller . '.php');
new $Controller;
```
En el código anterior, se analiza la existencia de la variable **$_GET['view']**, la cual tendrá el nombre del controlador a solicitar. Si este existe, se incluye y se instancia, si no existe instancia errorController, el controlador que se encarga de mostrar un error 404 personalizado.

Al entrar por defecto al sitio web, es decir www.url.com/ no se define **view** por lo que se llama a homeController, el controlador de mostrar la página de inicio.

### URL's Amigables
Con solo añadir en **.htaccess** y agregar al final lo siguiente:
```
RewriteEngine on
RewriteRule ^(\w+)/?$ index.php?view=$1
```
Ya podemos desplazarnos entre páginas de la siguiente manera:
```
  http://url.com/controlador/
```

### La clase Controllers
La clase Controllers está ubicada en el kernel del framework, es decir **./core/kernel/Controllers.php**, al abrir el archivo veremos una documentación detallada acerca de cada elemento en él. Se puede apreciar a simple vista que es una clase abstracta, es decir, que no puede ser instanciada la clase Controllers, ésta existe solo para ser heredada por los controladores de nuestro sitio y distribuir de forma global funciones, propiedades y métodos entre todas las páginas (controladores) que tenga nuestra aplicación.

A continuación se explica en detalle cada propiedad de la clase Controllers

#### $this->template
La propiedad template, es el encargado de dar acceso, configurar e invocar las vistas en todos los controladores  de la aplicación. Es una instancia de **Twig_Environment**, el sistema maneja el sistema de plantillas **twig** pero eso es tema para otro punto en la documentación.
```php
#'templates' es el directorio por defecto en el que se tendrán las vistas de todo el sistema
$this->template = new Twig_Environment(new Twig_Loader_Filesystem('templates'), array(
      'cache' => 'templates/.compiler', #Directorio donde se compila la vista
```

#### $this->template->addGlobal('var',$b)
Este método de la propiedad template, hace que **twig** registre de forma global la variable 'var' con el contenido $b en todas las vistas de la aplicación. 

Por ejemplo está la linea **$this->template->addGlobal('session', $_SESSION);**, esto lo que hace es que en cualquier vista con hacer algo como **{{ session.hola }}** estaríamos desplegando en la vista $_SESSION['hola'], es decir estamos pasando todo el arreglo $_SESSION, de forma global a todas las vistas. 

Veamos otra aplicación útil, vamos a suponer que tenemos un sistema multilenguaje y queremos que desde nuestras vistas podamos acceder a los strings de lenguajes, los cuales tenemos en un archivo es.php y tiene la forma
```php
$_LNG['hola'] = 'Hello';
```
Es decir, cada string está almacenado en un arreglo $_LNG, de tal forma que en donde hagamos $_LNG['hola'] según el lenguaje cargado en el momento por algún mecanismo programado por nosotros, saldrá la traducción correspondiente. Como nos interesa tener esto en las vistas, lo pasamos de forma global a todas agregando:
```php
global $_LNG; #Para acceder a esta variable externa dentro de __construct() en Controllers
$this->template->addGlobal('lng', $_LNG); #Agregamos de forma global a todas las plantillas
```
Dentro de la plantilla twig, al hacer **{{ lng.hola }}** estaría apareciendo el texto "Hello" o el que deba aparecer según el lenguaje actual.

#### $this->isset_id 
La propiedad isset_id es un valor booleano que nos permitirá tener control en todo momento sobre la variable **$_GET['id']** que podamos utilizar para diversas situaciones, será true cuando esta variable sea numérica, mayor o igual a 1 y esté definida. La utilidad de la propiedad es para cuando necesitemos por ejemplo, mostrar el perfil de un usuario, el proceso sería algo como **?view=perfil&id=5** donde perfil sería el nombre del controlador e **id** sería la variable que en este caso contendría el id asociado en la base de datos del usuario, nos es útil saber que si alguien está visitando esa página, esté definido el ID, que sea un número y lógicamente mayor o igual a 1
```php
if($this->isset_id) {
 /*
   Llamar al método del modelo, ya que si se llama en este punto se tiene seguridad de que el ID 
   está definido y está en los parámetros correctos como para que entre a la base de datos, 
   se obtiene información y se manda a la vista 
  */
} else {
  Func::redir(); 
  /*
   Si entra aquí, es porque algún usuario está intentando entrar a ?view=perfil&id=algo
   ó ?view=perfil&id=-1 ó ?view=perfil, ciertamente este comportamiento no estaría permitido,
   por lo que redireccionamos al usuario a la página principal con la función redir() 
  */
}
```

#### $this->mode
La propiedad mode, existe para controlar las sub páginas de un controlador, tomemos como ejemplo la gestión de  usuarios en un panel administrativo.

Tendríamos que realizar un módulo para agregar un usuario, otro para editar un usuario, otro para eliminar un usuario y otro para listar todos los usuarios, ¿habría necesidad de crear un controlador para cada una? pues no, veamos el ejemplo concreto:
```php
switch ($this->mode) {
      case 'add':
        #Se invoca al método del modelo asociado que se encarga de agregar un usuario
        #Se invoca al método SOLO si asumimos que NO usaremos AJAX + API REST
        #Se invoca a la vista asociada a crear un usuario
      break;
      case 'edit':
        #Se invoca al método del modelo asociado que se encarga de agregar un usuario
        if($this->isset_id) {
          /*
          Además, como aquí editamos a un usuario, debemos pasar el id del usuario a editar
          Por lo que necesitamos usar isset_id para asegurarnos de que manejamos una ID dentro de los parámetros correctos
          Todo esto asuminedo que NO usaremos AJAX + API REST
          */
          #Se invoca a la vista asociada a editar un usuario
        } else {
          Func::redir();
        }     
      break;
      case 'del':
        #Se invoca al método del modelo asociado que se encarga de eliminar un usuario
        #¿Tenemos que utilizar isset_id otra vez? No, cuando veamos los Modelos entendermos porque aquí no se necesita.
      break;
      default:
        #Se invoca al método asociado al modelo que se encarga de extraer todos los usuarios de la base de datos
        #Se invoca a la vista asociada a mostrar todos los usuarios
      break;
    }
```
Así, podemos movernos entre las sub páginas de la siguiente manera, asumiendo que el controlador es "usuarios":
```
 ?view=usuarios&mode=add #entraría en el case 'add'
 ?view=usuarios&mode=edit&id=1 #entraría en el case 'edit' para editar al usuario de id 1
 ?view=usuarios&mode=del&id=1 #entraría en el case 'del' para eliminar al usuario de id 1
 ?view=usuarios #al no estar definido 'mode', se va al default
```

### Creando un Controlador
Sabiendo lo que nos ofrece la clase Controllers, crearemos nuestro primer controlador básico.

Los controladores de toda la aplicación están en **./core/controllers/** y el nombre de estos debe ser igual al nombre de la clase que contiene el archivo, ejemplo **micontroladorController.php**:
```php
class micontroladorController extends Controllers {

  public function __construct() {
    parent::__construct();
    echo $this->template->render('micontrolador/micontrolador.twig');
  }

}
```
**micontrolador**Controller, lo marcado en negrillas sería el nombre que deberíamos pasar por la variable ?view= para acceder a éste, por ejemplo al entrar en http://url.com/?view=micontrolador accederíamos a nuestro primer controlador. Sin embargo, nos toparíamos seguramente con un error en pantalla arrojado por Twig, indicando que no consigue la vista que queremos compilar.


¡Entonces hay que crear una vista!, las vistas se crean en **./templates/**, así que crearemos la carpeta **micontrolador/** dentro de **./templates/**, y dentro de **./templates/micontrolador/** debemos crear el archivo de la vista **micontrolador.twig**, ahora colocamos el texto que queramos en el, por ejemplo:
```twig
 {{ get.view }}
```

Y ya tendríamos listo nuestro primer controlador más básico.

#### parent::__construct();
La llamada del constructor a la clase padre, es decir a __construct() es obligatoria, puesto que si no hacemos esto no tendríamos acceso a ningún método o propiedad escrito en la clase Controllers.

Este constructor (el de la clase padre **Controllers**) acepta dos parámetros opcionales **booleanos**.


Si quisiéramos que nuestro nuevo controlador **micontrolador** fuese una página exclusiva para usuarios registrados y que estén logeados al momento de entrar en el controlador, bastaría con pasar el parámetro true al constructor de la clase padre, es decir
```php
parent::__construct(true);
```
Así automáticamente, cuando un usuario acceda a la página y no esté logeado, será redireccionado al home.


Además, como el controlador es quien renderiza la vista, **twig** nos ofrece una funcionalidad de caché bastante radical, esta se activa pasando **true** al segundo parámetro del constructor de la clase Controllers.
```php
/*
Esto configuraría a nuestro controlador actual para que sólo entren usuarios logeados y además,
se active el caché radical de twig.
*/
parent::__construct(true,true);
/*
Esto configuraría a nuestro controlador actual para que entren usuarios logeados o no logeados y además,
se active el caché radical de twig.
*/
parent::__construct(false,true);
```

El caché radical de Twig, nos compila una única vez la vista y **no la vuelve a actualizar más nunca**, es decir si tenemos que mostrar una vista con información totalmente estática, sería interesante activar el caché radical para que cada usuario que entre a esa página en el servidor, no consuma recursos cargando la información de nuevo si no que directamente omite cualquier nueva información y muestra la que esté en caché.

Si tuviésemos información de una base de datos, así se actualice ésta en la base de datos, cuando se entra al controlador y despliega la vista, **no hay cambio alguno**, es tan radical, que así modifiquemos el .twig de la vista y existe este caché radical, **tampoco hay cambios**

### Utilizando el generador de código PHP
El generador de código PHP del framework, es un sencillo script escrito en Python que se encarga de generar archivos base por nosotros. Vamos a crear un controlador con una vista utilizando el generador.

**se requiere python 2 instalado para que funcione**

Asumiendo que se tiene instalado, vamos a nuestra consola sea Windows/Mac/Linux:
```
cd /directorio/en/donde/esta/nuestro/framework/
python gen.py cv Hola
```

Luego de esto ya estaría creado y perfectamente configurado un controlador y una vista para ese controlador, así que si accedemos a http://url.com/?view=hola veremos el controlador perfectamente creado, podemos revisar en **./core/controllers/** y veremos un archivo llamado holaController.php con el contenido programado, igual pasará con la vista que fue generada en **./templates/hola/hola.twig**

**Una vez terminado de entender los controladores, recomiendo pasar a ver las vistas y dejar para el final los modelos**
