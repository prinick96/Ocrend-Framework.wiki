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