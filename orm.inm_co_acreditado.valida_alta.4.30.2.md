## valida_alta

Esta función pública se encarga de validar los datos necesarios para realizar un alta, verificando la existencia de ciertas claves en el array de datos proporcionado y validando los valores de acuerdo a patrones predefinidos.



### Signatura

```php

final public function valida_alta(array $inm_co_acreditado): bool|array

```
### Parámetros
- `$inm_co_acreditado` (array): Un array asociativo que contiene los datos del inmueble y del coacreditado.

### Retorna
- Tipo: `bool|array`
- Descripción: `true` si los datos son válidos, o un array que contiene los mensajes de error si alguno de los datos no es válido.


### Explicación Detallada
Validación de claves: Se verifica la existencia de las claves necesarias en el array $inm_co_acreditado utilizando la función valida_existencia_keys() del objeto validacion. Si alguna clave falta, se devuelve un mensaje de error.

Validación de patrones: Se itera sobre un conjunto de claves predefinidas y se verifica que los valores correspondientes en el array $inm_co_acreditado cumplan con los patrones predefinidos utilizando la función valida_pattern(). Si algún valor no cumple con el patrón, se devuelve un mensaje de error.

Validación de número de teléfono: Se verifica que el número de teléfono cumpla con el patrón predefinido utilizando la función valida_pattern(). Si el número no cumple con el patrón, se devuelve un mensaje de error.

Validación de celular: Se verifica que el número de celular cumpla con el patrón predefinido utilizando la función valida_pattern(). Si el número no cumple con el patrón, se devuelve un mensaje de error.

Retorno de datos o mensaje de error: Si todas las validaciones son exitosas, se devuelve true, indicando que los datos son válidos. De lo contrario, se devuelve un array que contiene los mensajes de error generados durante la validación.

### Ejemplos
```php
// Ejemplo: Validar datos para un alta
$datos_alta = [
    'lada' => '55',
    'numero' => '12345678',
    'celular' => '5543219876',
    'genero' => 'F',
    'correo' => 'usuario@example.com',
    'nombre_empresa_patron' => 'Empresa XYZ',
    'nrp' => '123456789',
    'lada_nep' => '55',
    'numero_nep' => '87654321',
    'nss' => '1234567890',
    'curp' => 'CURP123456',
    'rfc' => 'RFC123456',
];
$resultado_validacion = valida_alta($datos_alta);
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
final public function valida_alta(array $inm_co_acreditado): bool|array
    {
        $keys = array('lada','numero','celular','genero','correo','nombre_empresa_patron','nrp','lada_nep',
            'numero_nep','nss');
        $valida = $this->validacion->valida_existencia_keys(keys: $keys,registro:  $inm_co_acreditado);
        if(errores::$error){
            return $this->error->error(mensaje: 'Error al validar registro',data:  $valida);
        }

        $keys_val = array('nss','curp','rfc','lada','correo');

        foreach ($keys_val as $key){
            $valida = $this->validacion->valida_pattern($key, $inm_co_acreditado[$key]);
            if(!$valida){
                return $this->error->error(mensaje: 'Error al validar '.$key,data:  $this->validacion->patterns[$key]);
            }
        }

        $valida_numero = $this->validacion->valida_pattern('tel_sin_lada', $inm_co_acreditado['numero']);
        if(!$valida_numero){
            return $this->error->error(mensaje: 'Error al validar numero',data:
                $this->validacion->patterns['tel_sin_lada']);
        }

        $valida_celular = $this->validacion->valida_pattern('telefono_mx', $inm_co_acreditado['celular']);
        if(!$valida_celular){
            return $this->error->error(mensaje: 'Error al validar celular',data:
                $this->validacion->patterns['telefono_mx']);
        }

        return true;
    }
```