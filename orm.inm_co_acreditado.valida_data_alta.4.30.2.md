## valida_data_alta

Esta función pública se encarga de validar los datos necesarios para realizar un alta, verificando la existencia de ciertas claves en el array de datos proporcionado.



### Signatura

```php

final public function valida_data_alta(array $inm_co_acreditado): bool|array

```
### Parámetros
- `$inm_co_acreditado` (array): Un array asociativo que contiene los datos del inmueble y del coacreditado.

### Retorna
* **true|array**:  `true` si los datos son válidos, o un array que contiene los mensajes de error si alguno de los datos no es válido.


### Explicación Detallada
Validación de claves: Se verifica la existencia de las claves 'nombre', 'apellido_paterno', 'nss', 'curp', 'rfc' y 'apellido_materno' en el array $inm_co_acreditado utilizando la función valida_existencia_keys() del objeto validacion. Si alguna clave falta, se devuelve un mensaje de error.

Segunda validación de claves: Se verifica la existencia de las claves 'nombre', 'apellido_paterno', 'nss', 'curp' y 'rfc' en el array $inm_co_acreditado. Si alguna clave falta, se devuelve un mensaje de error.

Retorno de datos o mensaje de error: Si ambas validaciones son exitosas, se devuelve true, indicando que los datos son válidos. De lo contrario, se devuelve un array que contiene los mensajes de error generados durante la validación.

### Ejemplos
```php
// Ejemplo: Validar datos para un alta
$datos_alta = [
    'nombre' => 'Juan',
    'apellido_paterno' => 'Pérez',
    'nss' => '1234567890',
    'curp' => 'PERJ890101HDFXYZ01',
    'rfc' => 'PERJ890101ABC',
    'apellido_materno' => 'Gómez'
];
$resultado_validacion = valida_data_alta($datos_alta);
if ($resultado_validacion === true) {
    // Los datos son válidos, continuar con el proceso de alta
    echo "Los datos son válidos.";
} else {
    // Manejar los mensajes de error
    echo "Hubo errores en la validación: ";
    var_dump($resultado_validacion);
}


```

### Código de la Función
```php
final public function valida_data_alta(array $inm_co_acreditado): true|array
    {
        $keys = array('nombre','apellido_paterno','nss','curp','rfc','apellido_materno');
        $valida = $this->validacion->valida_existencia_keys(keys: $keys,registro:  $inm_co_acreditado,
            valida_vacio: false);
        if(errores::$error){
            return $this->error->error(mensaje: 'Error al validar registro',data:  $valida);
        }

        $keys = array('nombre','apellido_paterno','nss','curp','rfc');
        $valida = $this->validacion->valida_existencia_keys(keys: $keys,registro:  $inm_co_acreditado);
        if(errores::$error){
            return $this->error->error(mensaje: 'Error al validar registro',data:  $valida);
        }

        return true;
    }
```