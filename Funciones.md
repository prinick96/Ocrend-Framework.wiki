## Funciones

Las funciones en Ocrend Framework deberán ser creadas en la clase **Func**, ubicada en **./core/models/Func.php** cómo métodos estáticos. 

Es decir, crear archivos como MiFuncion.php y por cada función que crees debas incluir el archivo que la contiene, es un poco tedioso, por lo cual conviene más crear tu nueva función dentro de la clase Func, como un método estático. Ésta función sólo se cargará cuándo la llames tú, pero con la ventaja de que no necesitas incluirla en una ruta principal o cada vez que la quieras usar.


Se pretende que **ninguna función llame a la base de datos**, que éstas solo sean para cumplir objetivos específicos sin necesidad de una conexión con la base de datos ya que para ésta tarea están los Modelos.


Si buscas tener a la mano algo que de forma global, llame a la base de datos para realizar X tarea, lo ideal entonces es crear la cómo un método protected en **./core/kernel/Models.php**, y así ésta estará disponible por herencia en cualquiera de tus modelos.

### Creación de funciones

Simplemente hay que ir a **./core/models/Func.php** y añadir un nuevo método estático:
```php
/**
  * ¿Qué hace tu función? es importante documentar!
  *
  * @param tipo_de_dato $parametro: ¿Qué hace este parámetro? (claro, si es que recibe alguno)
  *
  * @return tipo_de_dato_retornado : ¿Qué es eso que retorna y por qué? (claro, si es que retorna algo)
  * En caso de que no retorne nada, coloca @return void
*/
   # Si no retorna nada, no debes colocar nada en tipo_de_dato_retornado
   final public static function mi_funcion(tipo_de_dato $parametro) : tipo_de_dato_retornado  {
       # ... código
   }
```

Ahora, desde cualquier punto de tu aplicación podrás llamarla como 
```php
Func::mi_funcion(...);
```

### percent()

Calcula el porcentaje de una cantidad.


Recibe como **primer parámetro** el porcentaje a calcular.

Recibe como **segundo parámetro** la cantidad a la cual se le va a calcular el porcentaje.
```php
echo Func::percent(10,200); # Mostrará en pantalla 20, que es el 10% de 200
```

### convert()

Da unidades de peso a un integer según sea su tamaño asumido en bytes. Recibe como parámetro el peso en bytes.


Retorna un string con el formato 100 kb
```php
echo Func::convert(1024); # Mostrará en pantalla 1 kb
```

### redir()

Redirecciona a otra página, recibe como parámetro el sitio a donde se va a direccionar, si no se pasa ningún parámetro redireccionará a la página principal definida en **URL** dentro de **config.php**

```php
# Alerta: ¡Cuidado se coloca un echo antes de usar esta función!
Func::redir('error/');
```

O a otro sitio externo.
```php
Func::redir('http://www.ocrend.com');
```

### send_mail()

Envía un email con formato HTML a un destinatario. **Para poder enviar el correo, PHPMailer se conecta a los datos configurados en config.php**

string $email, string $name, string $HTML, string $titulo

Recibe como **primer parámetro** el correo electrónico a donde se enviará el email.

Recibe como **segundo parámetro** el nombre del destinatario.

Recibe como **tercer parámetro** el contenido del email en HTML o texto limpio.

Recibe como **cuatro parámetro** el asunto del email.


Devuelve **true** si se envió con éxito el email, de lo contrario un **string**con la información del error dictada por **PHPMailer**
```php
$HTML = '<html><head><link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css" integrity="sha384-1q8mTJOASx8j1Au+a5WDVnPi2lkFfwwEAa8hDDdjZlpLegxhjVME1fgjWPGmkzs7" crossorigin="anonymous"></head>
<body style="font-family: Verdana;">
  <section>Hola esto es un ejemplo!</section>
</body>
</html>';

$email = Func::send_mail('email_a_donde_se_envia@dominio.com','Nombre del destinatario',$HTML,'Asunto');
if(true === $email) {
  echo 'Enviado!';
} else {
  echo 'ERROR: ' . $email;
}
```

### pager()

Crea un paginador con números en bootstrap, manejando variables **get** llamadas "pag".


Recibe como **primer parámetro** la URL base que permanecerá estática entre las páginas.

Recibe como **segundo parámetro** la cantidad de páginas máximas, como resultado de count en una query.

```php
echo Func::pager('controlador/parametro1/parametro2/?p=0',5);
```

**En la lista de reproducción de youtube hay una explicación más extensa.**

### get_gravatar()

Obtiene el gravatar de un determinado email.

Recibe como **primer parámetro** el email.

Recibe como **segundo parámetro** el tamaño final de la imagen en pixels, sólo un integer y será LxL.

```php
echo '<img src="', Func::get_gravatar('princk093@gmail.com',32) , '" />';
```

### AllFull()
La función analiza que todos los datos de un arreglo estén totalmente llenos, como generalmente se recibe información de un formulario por **$_POST** o **$_GET**, éstos son arreglos, si en algún punto queremos que todos los datos recibidos de un formulario $_POST por ejemplo, estén llenos, llamamos a la función y esta nos dirá si están o no todos llenos.
```php
if(Func::AllFull($_POST)){
 #... Todos los campos están llenos
} else {
 #... Al menos uno no está lleno
}
```
El método devuelve **true** cuando todos están llenos, **false** cuando al menos uno está vacío.


[Capítulo Anterior](https://github.com/prinick96/Ocrend-Framework/wiki/Modelos) - [Siguiente Capítulo](https://github.com/prinick96/Ocrend-Framework/wiki/Firewall)