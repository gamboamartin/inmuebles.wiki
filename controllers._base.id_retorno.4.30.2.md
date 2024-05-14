## id_retorno

Esta función privada se encarga de obtener y validar el ID de retorno desde la variable `$_POST`.
 *
 * - Si se ha enviado un ID de retorno a través del método POST, se limpia y valida su formato como entero.
 * - Si no se ha enviado un valor válido o no es numérico, devuelve un mensaje de error.

### Signatura

```php

private function id_retorno(): int|array

```
### Parámetros
**Sin parametros**


### Retorna
* **int|array**: El ID de retorno como un entero si es válido, o un mensaje de error si no es válido.


### Explicación Detallada

1. **Inicialización del valor predeterminado**: La función comienza inicializando la variable `$id_retorno` con un valor predeterminado de -1. Esto se hace para asegurarse de que haya un valor definido en caso de que no se encuentre ningún ID de retorno en la solicitud POST.

2. **Verificación de la existencia del ID de retorno**: Luego, la función verifica si se ha enviado un ID de retorno a través del método POST utilizando la función `isset($_POST['id_retorno'])`.

3. **Limpieza y almacenamiento del ID de retorno**: Si se encuentra un ID de retorno en la solicitud POST, la función limpia el valor utilizando la función `trim()` para eliminar espacios en blanco alrededor del valor y lo asigna a la variable `$id_retorno`. Además, elimina el valor del ID de retorno del arreglo POST utilizando `unset($_POST['id_retorno'])` para evitar reutilización accidental.

4. **Validación del formato del ID de retorno**: A continuación, la función verifica si el valor del ID de retorno es numérico utilizando la función `is_numeric()`. Si el valor no es numérico, la función devuelve un mensaje de error utilizando el método `error()` de la clase actual.

5. **Retorno del ID de retorno válido**: Finalmente, si el valor del ID de retorno pasa todas las validaciones, se devuelve como un entero utilizando `(int)$id_retorno`.

6. **Retorno del mensaje de error**: En caso de que el valor del ID de retorno no sea válido, se devuelve un mensaje de error indicando que el ID de retorno debe ser un entero.

### Ejemplos
```php
// Ejemplo 1: Obtener el ID de retorno y procesarlo si es válido
$id_retorno = id_retorno();
if (is_int($id_retorno)) {
    // Procesar el ID de retorno válido
    echo "ID de retorno válido: $id_retorno";
} else {
    // Manejar el mensaje de error
    echo "Error: $id_retorno";
}
php
// Ejemplo 2: Manejar el ID de retorno en un formulario HTML
<form method="post" action="">
    <input type="text" name="id_retorno">
    <button type="submit">Enviar</button>
</form>

// Ejemplo 3: Tratar el ID de retorno recibido en una solicitud POST
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $id_retorno = id_retorno();
    if (is_int($id_retorno)) {
        // Procesar el ID de retorno válido
        echo "ID de retorno válido: $id_retorno";
    } else {
        // Manejar el mensaje de error
        echo "Error: $id_retorno";
    }
}

```

### Código de la Función
```php
private function id_retorno(): int|array
    {
        $id_retorno = -1;
        if(isset($_POST['id_retorno'])){
            $id_retorno = trim($_POST['id_retorno']);
            unset($_POST['id_retorno']);
        }
        if(!is_numeric($id_retorno)){
            return $this->error->error(mensaje: 'Error id_retorno debe ser un entero', data: $id_retorno,
                es_final: true);
        }
        return (int)$id_retorno;
    }
```