## Generador de código

**El generador de código está escrito en Python, para poder utilizarlo se requiere tener el intérprete de Python instalado.**


Tiene como propósito ahorrar la tediosa tarea de escribir constantemente el mismo código cada vez que necesitemos crear un controlador, una vista, un modelo o crear una petición a la API REST, su uso es muy básico y se pude encontrar ayuda guiada de comandos con sólamente escribir:
```
python gen.py -ayuda
```

### Cómo crear un controlador

Simplemente con escribir el comando
```
python gen.py c Micontrolador
```

Se creará un fichero en **./core/controllers/micontroladorController.php** con el correspondiente contenido de un controlador, este contenido se carga desde **./generator/c.g**, si modificamos directamente esa plantilla podremos modificar qué se escribe en un controlador.
```php
<?php

class {{controller}} extends Controllers {

  public function __construct() {
    parent::__construct();
    echo $this->template->render('{{view}}/{{view}}');
  }

}

?>
```

**{{controller}}** es el identificador en donde se colocará el nombre del controlador generado.
**{{view}}** es el identificador con nombre de la vista generada asociada al controlador.

[Capítulo Anterior](https://github.com/prinick96/Ocrend-Framework/wiki/Debug) - [Siguiente Capítulo](https://github.com/prinick96/Ocrend-Framework/wiki/Vistas)

### Cómo crear un modelo

Simplemente con escribir el comando
```
python gen.py m Mimodelo
```

Se creará un archivo en **./core/models/Mimodelo.php**, el contenido de este archivo se carga desde **./generator/m.g**, si modificamos este archivo directamente podremos modificar lo que se escribe al momento de crearse un modelo.
```php
<?php

final class {{model}} extends Models implements OCREND {

  public function __construct() {
    parent::__construct();
  }

  public function __destruct() {
    parent::__destruct();
  }

}

?>
```

**{{model}}** es el identificador del nombre que se ha generado para el modelo.

### Cómo crear un modelo asociado a la API REST

Simplemente con escribir alguno de estos dos comandos
```
python gen.py ma:get Mimodelo
```
```
python gen.py ma:post Mimodelo
```

Se creará un archivo en **./core/models/Mimodelo.php**, el contenido de este archivo se carga desde **./generator/ma.g**, si modificamos este archivo directamente podremos modificar lo que se escribe al momento de crearse un modelo.
```php
<?php

final class {{model}} extends Models implements OCREND {

  public function __construct() {
    parent::__construct();
  }

  final public function Foo(array $data) : array {
    # ...
    return array('success' => 0, 'message' => 'funcionando');
  }

  public function __destruct() {
    parent::__destruct();
  }

}

?>
```

**{{model}}** es el identificador del nombre que se ha generado para el modelo.

Además de el archivo propio del modelo, según el método elegido para la API REST, se editará **./api/http/get.php** ó **./api/http/post.php**, el método se define seguido de los dos puntos luego de la **a** en el comando, a:**get**, a:**post**

Al editarse alguno de los dos archivos se generará esta estructura al final del archivo correspondiente al método:
```php
/**
  * ¿que hace (el modelo que se invoca desde aqui)?
  * @return ¿que retorna?, ¡un json por favor!
*/
$app->{{MÉTODO}}('/mimodelo',function($request, $response){

  $reg = new Mimodelo();
  $response->withJson($reg->Foo($_{{MÉTODO}}));

  return $response;
});
```

Donde **{{MÉTODO}}** es el nombre del método elegido según sea el caso será get o post.