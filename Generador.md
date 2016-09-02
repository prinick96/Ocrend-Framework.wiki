## Generador de código

**El generador de código está escrito en Python, para poder utilizarlo se requiere tener el intérprete de Python instalado.**


Tiene como propósito ahorrar la tediosa tarea de escribir constantemente el mismo código cada vez que necesitemos crear un controlador, una vista, un modelo o crear una petición a la API REST, su uso es muy básico e intuitivo.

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

Donde **{{MÉTODO}}** es el nombre del método elegido, según sea el caso será get o post. El contenido colocado aquí se genera directamente dentro del archivo **gen.py**


Adicional a la modificación del archivo en la API REST, se genera un tercer archivo **JavaScript** que contiene un código básico para la comunicación vía AJAX en **./views/app/js/mimodelo.js**, el contenido de este archivo estará directamente ligado al contenido método elegido. La plantilla desde donde se toma este archivo está ubicada en **./generator/js.g**
```javascript
$('#{{view}}').click(function(){

  var error_icon = '<span class="glyphicon glyphicon-exclamation-sign" aria-hidden="true"></span> ',
      success_icon = '<span class="glyphicon glyphicon-ok" aria-hidden="true"></span> ',
      process_icon = '<span class="fa fa-spinner fa-spin" aria-hidden="true"></span> ';

  $('#ajax_{{view}}').removeClass('alert-danger');
  $('#ajax_{{view}}').removeClass('alert-warning');
  $('#ajax_{{view}}').addClass('alert-warning');
  $("#ajax_{{view}}").html(process_icon  + 'Procesando por favor espere...');
  $('#ajax_{{view}}').removeClass('hide');

  $.ajax({
    type : "{{method}}",
    url : "api/{{api_rest}}",
    data : $('#{{view}}_form').serialize(),
    success : function(json) {
      var obj = jQuery.parseJSON(json);
      if(obj.success == 1) {
        $('#ajax_{{view}}').html(success_icon + obj.message);
        $("#ajax_{{view}}").removeClass('alert-warning');
        $("#ajax_{{view}}").addClass('alert-success');
        setTimeout(function(){
          location.reload();
        },1000);
      } else {
        $('#ajax_{{view}}').html(error_icon  + obj.message);
        $("#ajax_{{view}}").removeClass('alert-warning');
        $("#ajax_{{view}}").addClass('alert-danger');
      }
    },
    error : function() {
      window.alert('#{{view}} ERORR');
    }
  });
});
```

Donde **{{view}}** es el nombre de la vista asociada, que tiene el mismo nombre asociado al modelo.

**{{method}}** será get o post según sea el método elegido en el comando para al crear el modelo.

**{{api_rest}}** será la ruta en la API rest en donde apuntará ajax.

### Cómo crear una vista

Simplemente con escribir el comando
```php
python gen.py v MiVista
```

Esto generará en **./templates/mivista/mivista.phtml** el siguiente contenido:
```html
<?= $this->insert('overall/header') ?>
<body class="framework">

  <div class="logo">
    <h3><?= strtoupper(APP) ?></h3>
  </div>

  <div class="content">
    <div class="ocrend-welcome">
      <span class="ocrend-welcome">Vista Ejemplo</span>
      <span class="ocrend-welcome-subtitle">Ejemplo de Vista</span>
    </div>
    <div class="form-actions">
      <p>Ejemplo generador</p>

      <?= $this->insert('overall/modules') ?>

    </div>

    <?= $this->insert('overall/footer') ?>

  </div>
</body>
</html>
```
El contenido de la vista generada, la plantilla puede ser modificada si se edita el fichero **./generator/v.g**


Adicionalmente, si creamos un modelo y también una acción en la API REST, es decir si hacemos cualquiera de estos cuatro comandos:
```
python gen.py mvca:get Modulo
python gen.py mvca:post Modulo
python gen.py mva:get Modulo
gen.py mva:post Modulo
```
Además de generarse los respectivos modelos/controladores o ambos según el que usemos, se generará también la modificación en get.php o post.php según sea el caso y el javascript descrito anteriormente, sin embargo la vista que se genera contiene un formulario de ejemplo:
```html
<?= $this->insert('overall/header') ?>
<body class="framework">

  <div class="logo">
    <h3><?= strtoupper(APP) ?></h3>
  </div>

  <div class="content">
    <div class="ocrend-welcome">
      <span class="ocrend-welcome">Vista Ejemplo</span>
      <span class="ocrend-welcome-subtitle">Ejemplo de Vista</span>
    </div>
    <div class="form-actions">
      <p>Ejemplo generador</p>

      <form id="{{action}}_form" role="form">
        <div class="alert hide" id="ajax_{{action}}"></div>
        <div class="form-group">
          <label class="cole">Ejemplo:</label>
          <input type="text" class="form-control form-input" name="ejemplo" placeholder="Escribe algo..." />
        </div>
        <div class="form-group">
          <button type="button" id="{{action}}" class="btn red  btn-block">Enviar</button>
        </div>
      </form>

      <?= $this->insert('overall/modules') ?>
    </div>

    <?= $this->insert('overall/footer') ?>
    <script src="views/app/js/{{action}}.js"></script>

  </div>
</body>
</html>
```
El contenido de esta plantilla es modificable en el archivo **./generator/va.g**


Donde **{{action}}** es el nombre de la vista generada.

### Cómo crear un módulo CRUD completo

Con un simple comando, el generador puede crear un módulo CRUD entero, que incluya la base para creación / edición / eliminar / leer datos.

Al aplicar el comando, vamos a encontrarnos con que la edición y creación se hace vía API REST, mientras que la eliminación se hace por la URL. No tendríamos que tocar prácticamente nada en el controlador, sólo en la vista para añadir / quitar campos y en los modelos para trabajar la lógica, aunque ya los métodos estarán definidos. 
```
python gen.py crud Modulo
```
Para editar cualquier aspecto de las plantillas en el generador para el crud, dichas plantillas está en **./generator/crud/**

### Obtener más ayuda
```
python gen.py -ayuda
```

[Capítulo Anterior](https://github.com/prinick96/Ocrend-Framework/wiki/Debug) - [Siguiente Capítulo](https://github.com/prinick96/Ocrend-Framework/wiki/Vistas)