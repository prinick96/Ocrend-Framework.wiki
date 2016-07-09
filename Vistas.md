## Vistas

Las vistas son la parte no lógica de nuestra aplicación, aquella que contiene todo referente a diseño web, más que todo el HTML propio, previamente hemos visto el funcionamiento de los [Controladores]https://github.com/prinick96/Ocrend-Framework/wiki/Controladores) y sabemos que desde allí podemos renderizar una vista utilizando la propiedad **$this->template**
```
echo $this->template->render('carpeta/archivo');
```

También sabemos que la extensión por defecto para los archivos que contienen el HTML y fragmentos de PHP para la vista es **.phtml**, y que la ruta por defecto en donde se buscan todas las vistas es en **./templates**


Estos datos por defecto, pueden ser cambiados directamente desde **./core/kernel/Controllers.php**
```
$this->template = new League\Plates\Engine('templates','phtml');
```

### Pasar variables a la vista

Podemos pasar variables a nuestra vista para su uso, éstas pueden contener **cualquier cosa**, pueden ser objetos, arreglos, matríces, cubos, cubos dentro de cubos, enteros, booleanos, strings, flotantes, etc. 

Para ello sólo hemos de pasarlos dentro de un arreglo desde nuestro controlador, vamos a tomar de ejemplo la vista **home.phtml** y el controlador **homeController**, abrimos el controlador del home y vamos al a línea en la que se renderiza la vista.
```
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
En el arreglo <?= $un_arreglo['a'] ?>
Uno mas dos es <?= $entero + 2 ?>
¿Es verdad?: <?= $booleana ? 'Sí' : 'No' ?> # Simplemente usamos el [operador ternario](http://php.net/manual/es/language.operators.comparison.php) sobre la variable
Uno coma cinco por 10 es <?= $flotante * 10 ?> 
# Para que esta instrucción no de error obviamente test() debe ser un método de Miclase
En el objeto que estamos instanciando, el metodo test(): <?= $objeto->test() ?>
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


[Capítulo Anterior](https://github.com/prinick96/Ocrend-Framework/wiki/Generador) - [Siguiente Capítulo](https://github.com/prinick96/Ocrend-Framework/wiki/Api)