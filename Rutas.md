## Rutas (URL's Amigables)

Las rutas, son la solución para las URL's Amigables que ofrece Ocrend Framework, es importante saber que éstas no se manejan en el sistema como variables **$_GET**, para evitar que posibles caracteres allí activen alertas innecesarias del **Firewall**, sin embargo aquí se presenta una solución para garantizar seguridad en estas rutas.


Existen tres rutas básicas por defecto, predefinidas por el mismo framework, sin embargo estas no son las únicas que podemos manejar, más adelante se explica en detalle como añadir más rutas a nuestro sistema, pero antes veamos cómo funcionan y cómo usar las rutas que trae el framework por defecto.


La arquitectura de las rutas por defecto es **controlador/metodo/id** la utilidad de estas tres rutas ha sido descrita en el capítulo de [Controladores](https://github.com/prinick96/Ocrend-Framework/wiki/Controladores) y se ha explicado como acceder a ellas desde un Controlador.

![Funcionamiento del Framework](http://i.imgur.com/terPeXC.jpg?1)

El diagrama muestra cómo la información entra a través de index.php, que es en lanzador y quien carga todo el núcleo del framework, esta información solicitada por url, a través de URL amigables o el método tradicional de variables **$_GET**, es filtrada por el **Firewall**, luego pasa por el **Router** quien verifica siempre al inicio, las tres rutas básicas, y luego la información al final llega al **Controlador**.

### getController()
Cuándo la información llega al Controlador, el Router tiene siempre un Controlador. Qué en este caso sería la primera ruta básica:
```
http://url.com/controlador/
```
En caso de que no exista la primera ruta básica, el Router toma por defecto al controlador homeController.


La cadena del controlador sólo acepta caracteres alfanuméricos, por lo que si este se topa con caracteres como '-,+/ñáéíóú, en fin cualquier caracter no alfanumérico, será ignorado y tomará por defecto a homeController
getController() nos devuelve siempre al controlador que esté siendo utilizado.

### getMethod()
Éste método nos da información acerca de la segunda ruta básica, para que esta pueda existir debe existir también la ruta del controlador, es decir
```
http://url.com/controlador/metodo/
```
Ya que si intentamos hacer algo como:
```
http://url.com/metodo/
```
Estaríamos intentando llamar a un **controlador** llamado **metodoController**. 


La cadena del método **no tiene restricción alguna**, en getId() se explica este motivo.
getMethod() siempre nos devuelve el metodo que esté actualmente solicitándose, si no existe, este devolverá **null**

### getId()
Éste método nos da información acerca de la tercera y ruta básica, para que esta pueda existir debe existir también la ruta controlador y la ruta método.
```
http://url.com/controlador/metodo/id/
```
Algo **muy importante** es que a pesar de ser un id, **no necesariamente debe ser numérico**, el Router no tiene ninguna sentencia que bloquee el acceso cuando éste no sea un número, o contenga caracteres especiales como el asterisco, o palabras clave que tiende a bloquear el framework, igual que el **método**, ya que se ha decidido dejar a libre uso estas dos últimas rutas al programador.

### Colocar restricciones de acceso al método o al id

Para dar restricciones de acceso, debemos hacerlo ya directamente desde el controlador. Para esto debemos conocer los [Helpers](https://github.com/prinick96/Ocrend-Framework/wiki/Helpers). Aunque se presentará de forma breve su uso en este capítulo para introducirlos y poder aplicarlos.


Básicamente un **helper** es una librería auxiliar de funciones clasificadas por categoría, sin más, podemos empezar a usarlos.

Para llamar a un helper, debemos hacer:
```php
# La carga
Helper::load('nombre_del_helper');
# Y para usarlo
NombreDelHelper::funcion_en_el_helper();
```

Entendiendo esto, usaremos el helper **Strings**:

Limitando a caracteres alfanuméricos el método o la id:
```php
Helper::load('strings');

#Para hacer la restricción al método se utiliza $this->route->getMethod()
#Para hacer la restricción al id se utiliza $this->route->getId()
#Para este ejemplo, solo utilizaré $this->route->getMethod() para cada uno

# Restricción alfanumérica
if(null != $this->route->getMethod() and Strings::alphanumeric($this->route->getMethod())) {
  # Hay acceso
  $metodo = $this->route->getMethod();
} else {
  # No hay acceso, redireccionamos al home y detenemos la ejecución
  Func::redir();
  exit;
}

# Restricción de sólo letras
if(null != $this->route->getMethod() and Strings::only_letters($this->route->getMethod())) {
  # Hay acceso
  $metodo = $this->route->getMethod();
} else {
  # No hay acceso, redireccionamos al home y detenemos la ejecución
  Func::redir();
  exit;
}

# Restricción de solo números (sí, el método también lo podemos agarrar como un número si queremos)
if(is_numeric($this->route->getMethod())) {
  # Hay acceso
  $metodo = $this->route->getMethod();
  # Ya que es un número, si nos da la gana, podemos colocarlo como id
  $id = $this->route->getMethod();
  /*
   * Pero recomiendo que, si se va a utilizar como, añadir también a la condición 'and $this->route->getMethod() >= 1'
   * Y recomiendo aún más que si necesitamos manejar un ID, lleguemos a la ruta del ID,
    si no ocuparemos un método, podemos poner cualquier cosa en el como por ejemplo controlador/ver/id y captamos directamente el ID con $this->route->getId()
  */
} else {
  # No hay acceso, redireccionamos al home y detenemos la ejecución
  Func::redir();
  exit;
}

# ... resto del código, puedo usar $metodo/$id aquí

```
