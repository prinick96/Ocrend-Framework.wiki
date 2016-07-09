## Vistas

Las vistas son la parte no lógica de nuestra aplicación, aquella que contiene todo referente a diseño web, más que todo el HTML propio, previamente hemos visto el funcionamiento de los [Controladores](https://github.com/prinick96/Ocrend-Framework/wiki/Controladores) y sabemos que desde allí podemos renderizar una vista utilizando la propiedad **$this->template**
```php
echo $this->template->render('carpeta/archivo');
```

También sabemos que la extensión por defecto para los archivos que contienen el HTML y fragmentos de PHP para la vista es **.phtml**, y que la ruta por defecto en donde se buscan todas las vistas es en **./templates**


Estos datos por defecto, pueden ser cambiados directamente desde **./core/kernel/Controllers.php**
```php
$this->template = new League\Plates\Engine('templates','phtml');
```

### Pasar variables a la vista

Podemos pasar variables a nuestra vista para su uso, éstas pueden contener **cualquier cosa**, pueden ser objetos, arreglos, matríces, cubos, cubos dentro de cubos, enteros, booleanos, strings, flotantes, etc. 

Para ello sólo hemos de pasarlos dentro de un arreglo desde nuestro controlador, vamos a tomar de ejemplo la vista **home.phtml** y el controlador **homeController**, abrimos el controlador del home y vamos al a línea en la que se renderiza la vista.
```php
/*
 * render() recibe dos parámetros, el primero es la vista a renderizar, y el segundo es un arreglo con las variables
 * que deseamos pasar a nuestra vista, ya sabemos qué contenido pueden tener las mismas.
*/
echo $this->template->render('home/home', array(
  'mivariable' => 'Mundo'
));
```
Ahora desde **home/home.phtml** podemos simplemente escribir en algún punto de nuestro HTML lo siguiente:
```php
Hola <?= $mivariable ?>
```
Esto nos imprimirá en pantalla **Hola Mundo**. Se puede notar que el nombre del índice asociativo que coloquemos en el arreglo será el nombre de la variable que tenemos que usar en la vista.


Podemos pasar cuantas variables queramos:
```php
echo $this->template->render('home/home', array(
  'mivariable' => 'Mundo', 
  'un_arreglo' => array('a' => 1, 'b' => 2),
  'entero' => 1,
  'booleana' => true,
  'flotante' => 1.5,
  # Para que esta instrucción no de error, obviamente debe existir Miclase en algún sitio
  'objeto' => new Miclase
));
```

Podríamos hacer cosas como estas:
```php
Hola <?=  $mivariable ?>
```
```php
En el arreglo <?= $un_arreglo['a'] ?>
```
```php
Uno mas dos es <?= $entero + 2 ?>
```
Simplemente usamos el [operador ternario](http://php.net/manual/es/language.operators.comparison.php) sobre la variable
```php
¿Es verdad?: <?= $booleana ? 'Sí' : 'No' ?> 
```
```php
Uno coma cinco por 10 es <?= $flotante * 10 ?> 
```
```php
# Para que esta instrucción no de error obviamente test() debe ser un método de Miclase
En el objeto que estamos instanciando, el metodo test(): <?= $objeto->test() ?>
```

### Estructuras selectivas (if, switch)

Se manejan exactamente de la misma manera, solo cambia un poco la sintaxis ya que se utiliza la [sintaxis alternativa](http://php.net/manual/en/control-structures.alternative-syntax.php) de PHP para estructuras de control.

#### If():
Podemos hacer uso del condicional IF y evaluar expresiones tal como lo hacemos en PHP, tomemos de ejemplo:
```php
<?php if(true): ?>
  Hola es verdadero
<?php else: ?>
  Hola es falso
<?php endif ?>
```

Para trabajar con else if, sería algo como:
```php
<?php if(1 == 2): ?>
  1 es igual a 2
<?php elseif(2 == 2): ?>
  2 es igual a 2
<?php else: ?>
  ¿Qué?
<?php endif ?>
```

#### Switch():
La estructura switch se debe escribir de la siguiente manera:
```php
<?php switch('ocrend'): ?>
  <?php case 'algo': ?>
    Algo
  <?php break ?>
  <?php case 'ocrend': ?>
   Ocrend
  <?php break ?>
  <?php default: ?>
   Default
  <?php break ?>
<?php endswith ?>
```

Todo esto, evidentemente se puede utilizar con cualquier variable que pasemos a la vista al momento de renderizar.

### Estructuras repetitivas (for, foreach, while)

Todas mantienen exactamente el mismo comportamiento pero se utilizan con una sintaxis un poquito distinta pero aún así familiar y de fácil adaptación si nunca se ha usado.

#### For():
El elemental for, se utiliza de la siguiente manera:
```php
<ul>
  <?php for($x = 0; $x <= 10; $x++): ?>
     <li><?= $x ?></li>
  <?php endfor ?>
</ul>
```

### While():
El esencial while, se puede utilizar así:
```php
<ul>
   <?php $x = 0 ?>
   <?php while ($x <= 10): ?>
      <li><?= $x++ ?></li>
   <?php endwhile ?>
</ul>
```
Si no queremos que se imprima mientas se incrementa el **$x++**, en vez de utilizar **<?= ?>** usamos **<?php ?>**

#### Foreach():
Para utilizar el foreach, necesitamos iterar sobre un arreglo o sobre un objeto que se pueda iterar.
```php
<ul>
  <?php $arreglo = array('a','b','c','d') ?>
  <?php foreach($arreglo as $a): ?>
      <li><?= $a ?></li>
  <?php endforeach ?>
</ul>
```

### Tratar arreglos desde la vista

Primero que nada, pasemos unos cuantos arreglo a la vista:
```php
echo $this->template->render('home/home', array(
  'un_arreglo' => array('a' => 1, 'b' => 2),
  'otro_arreglo' => array('uno','dos')
));
```

Para llamarlos desde la vista, lo debemos hacer exactamente igual que en PHP.
```php
<?= $un_arreglo['b'] ?> ó <?= $un_arreglo[1] ?>
<?= $otro_arreglo[0] ?>
```

Para iterar sobre un arreglo:
```php
<?php foreach($un_arreglo as $a): ?>
  <p><?= $a ?></p>
<?php endforeach ?>
```

Veamos como iterar sobre los elementos que hemos traído de una base de datos:
```php

# Desde nuestro modelo tenemos
public function mimetodo() {
  return $this->db->select('*','users');
}

# Desde nuestro controlador hacemos ( obviamente debe existir el modelo Mimodelo, con el método mimetodo() dentro )
$e = new Mimodelo;
echo $this->template->render('home/home', array(
  'usuarios' => $e->mimetodo()
));

# Desde nuestra vista en home/home, simplemente iteramos como un arreglo más (en este caso matriz)
<?php foreach($usuarios as $u): ?>
<ul>
  <li>Id: <?= $u['id'] ?></li>
  <li>Email: <?= $u['email'] ?></li>
  <li>Email: <?= $u['user'] ?></li>
</ul>
<br />
<?php endforeach ?>

```

### Usar helpers y funciones desde la vista

Para utilizar un helper, este **debe ser previamente cargado desde el controlador que renderiza la vista**, para ver como cargar un helper, ir a la documentación acerca de los [Helpers](https://github.com/prinick96/Ocrend-Framework/wiki/Helpers)

```php
# Desde nuestro controlador
Helper::load('files');
echo $this->template->render('home/home');

# Desde la vista
La extensión es <?= Files::get_file_ext('hola.jpg') ?>
```

Para utilizar una función, simplemente bastaría con hacer desde la vista:
```php
<img src="<?= Func::get_gravatar('princk093@gmail.com',50) ?>" />
```

### Acceder a variables nativas globales y funciones nativas de PHP
Podemos en todo momento, acceder a **cualquier** función/variable nativa de PHP, ejemplos:
```php
<?= $_SESSION['misesion'] ?>
<?= $_GET['variableget'] ?>
<?= $_POST['variablepost'] ?>
<?= $_FILES['archivo']['name'] ?>
<?= $_SERVER['REMOTE_ADDR'] ?>
<?= strtolower('HOLA QUE HAY') ?>
<?php if(is_numeric('1')): ?>
  Sí
<?php endif ?>
```

### Obtener mayor información

El motor de plantillas que se utiliza es **Plates PHP**, se puede encontrar extensa documentación desde YouTube y desde su página oficial en [Plates](http://platesphp.com/)

[Capítulo Anterior](https://github.com/prinick96/Ocrend-Framework/wiki/Generador) - [Siguiente Capítulo](https://github.com/prinick96/Ocrend-Framework/wiki/Api)