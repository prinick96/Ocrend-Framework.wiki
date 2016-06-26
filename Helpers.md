## Helpers

Los **Helpers** son bibliotecas de funciones clasificadas por categorías, éstas se cargan de una manera óptima y sólo las llamaremos cuando las necesitemos. 

En la versión **1.0** se ha introducido unos pocos helpers, con el tiempo y apoyo de la comunidad se podrá agregar más Helpers, **para contribuir con un Helper o más funciones para uno ya existente**, puedes dejarlo en comentarios y será colocado en las próximas versiones del Framework.

Vamos a documentar los únicos Helpers realizados por el momento, a medida que se me ocurran otras necesidades iré añadiendo estas funciones a los Helpers existentes hasta llegar a tener una librería bastante completa.

**Arrays**, **Files** y **Strings**, estos se ubican en **./core/kernel/helpers/**

### Cómo cargar un helper para usarlo

Para llamar a un Helper, sólo basta con cargarlo una única vez de la siguiente manera:
```php
# Cargamos por ejemplo, el helper Strings
Helper::load('strings');
```
Y listo, ya podemos acceder a todas las funciones del helper strings, para acceder a una función solamente hay que hacer:
```php
# En cualquier punto del programa después de que se haya cargado previamente el helper
echo Strings::amigable_time( time() - (60*60*24*2) );
# Absolutamente todas las funciones en los helpers, son métodos estáticos
```
El helper de arriba, nos mostraría en pantalla **'Hace 2 días'**, esta función **amigable_time** será detallada más abajo en la sección de Strings, pero basta con saber que si le pasamos un tiempo en segundos, nos devolverá cuánto tiempo ha pasado hasta ahora desde ese tiempo con ese formato amigable.


Podemos cargar todos los helpers que necesitemos ocupar.
```php
Helper::load('strings');
Helper::load('arrays');
Helper::load('files');
```
Se puede apreciar que, para cargar el Helper solo hay que escribir en minúsculas preferiblemente, el nombre del archivo del helper ubicado en **./core/kernel/helpers/** que posee el mismo nombre que la clase misma.


Pasemos a documentar los helpers existentes hasta ahora.

### Arrays

Helper encargado de manejo de arreglos.

#### get_key_by_index()

Devuelve el índice numérico relacionado con el índice asociativo de un arreglo, por ejemplo.
```php
$arreglo = array(
 'hola' => 'mundo',
 'que' => 'haces',
 'como' => 'estás'
);
```
Cómo hacemos para saber qué número secuencial está asociado al índice **'que'**?, vale con solo mirarlo sabemos que es la posición 1, ya que si hacemos **$arreglo[1]** obtendremos el string 'haces', pero ¿qué pasa si no lo podemos ver? y necesitamos de una función que nos devuelva ese número para poder utilizarlo en algún algoritmo. Pues llamamos al helper arrays y accedemos a esta función que recibe dos parámetros.


El **primer parámetro** es el nombre del índice a averiguar.
El **segundo parámetro** es el arreglo.

```php
# Queremos obtener la posición del arreglo asociada al índice asociativo 'como'
$n = Arrays::get_key_by_index('como',$arreglo);
# Entonces
$n === 2

# Probamos con un índice inexistente
$m = Arrays::get_key_by_index('blabla',$arreglo);
# Entonces
$n === -1
```

Esta función devolverá un número, que será la posición del arreglo asociada a ése indice asociativo, y devolverá -1 si no consigue el indice dentro del arreglo.

#### unique_array()

Elimina todos los elementos repetidos existentes en un arreglo. Recibe un solo parámetro, el arreglo a modificar.
```php
# Original
$arreglo = array(
 '1',
  1,
 '5',
  6
);
# Modificamos
$arreglo_nuevo = Arrays::unique_array($arreglo);
# Resultado
$arreglo_nuevo = array(
  1,
 '5',
  6
);
```
[StackOverflow](http://stackoverflow.com/questions/8321620/array-unique-vs-array-flip)

#### is_assoc()

Devuelve **true** si un arreglo es enteramente asociativo y **false** si no lo es, solo recibe un parámetro y es el arreglo a evaluar.
```php
$arreglo = array(
 'hola' => 'mundo',
 'que' => 'haces',
 'como' => 'estás'
);
$resultado = Arrays::is_assoc($arreglo);
# Entonces
$resultado === true

$arreglo = array(
 'hola' => 'mundo',
 'que' => 'haces',
 'estás'
);
$resultado = Arrays::is_assoc($arreglo);
# Entonces
$resultado === false
```

#### is_numeric_array()

Devuelve **true** si un arreglo es secuencial, y **false** si no lo es, sólo recibe un parámetro y es el arreglo a evaluar.

```php
$arreglo = array(
 'hola' => 'mundo',
 'que' => 'haces',
 'estás'
);
$resultado = Arrays::is_numeric_array($arreglo);
# Entonces
$resultado === false

$arreglo = array(
 'mundo',
 'haces',
 'estás'
);
$resultado = Arrays::is_numeric_array($arreglo);
# Entonces
$resultado === true

```

#### array_random_element()

Obtiene de forma aleatoria un elemento dentro de un arreglo, si tenemos:
```php
$arreglo = array('uno','dos','tres','cuatro','cinco', 'seis' => 6, 7, 'blabla');
# Sacamos un elemento random
$e = Arrays::array_random_element($arreglo);
# Entonces
$e === ('uno' xor 'dos' xor 'tres' xor 'cuatro' xor 'cinco' xor 6 xor 7 xor 'blabla')
# Es decir, un elemento aleatorio de entre todos los posibles, puede que sea distinto en cada ejecución, es random
```

### Files

### Strings

### Cómo añadir una función a un helper

### Cómo crear mi propio helper

### Cómo dar disponibilidad a un helper en una vista

[Capítulo Anterior](https://github.com/prinick96/Ocrend-Framework/wiki/Rutas) - [Siguiente Capítulo](https://github.com/prinick96/Ocrend-Framework/wiki/Modelos)