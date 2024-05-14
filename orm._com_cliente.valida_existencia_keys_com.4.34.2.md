## valida_existencia_keys_com

La función valida_existencia_keys_com se utiliza para verificar la existencia de claves específicas en un arreglo o objeto de entrada.

### Signatura

```php
private function valida_existencia_keys_com(array|stdClass $registro_entrada): bool|array
```
### Parámetros
- **$registro_entrada:** (array|stdClass) El arreglo u objeto que se va a verificar.

### Retorna
- **true:**  si todas las claves especificadas existen en el arreglo u objeto de entrada.
- **array:**  si hay errores durante la validación. El array contiene detalles sobre el error.




### Explicación Detallada
Verificación de Parámetros: Se comprueba que el parámetro $registro_entrada sea un arreglo o un objeto stdClass. Si no lo es, se devuelve un error.

Definición de Claves Requeridas: Se especifica un conjunto de claves que deben existir en el arreglo u objeto de entrada. Estas claves son:

* 'rfc'
* 'numero_exterior'
* 'lada_com'
* 'numero_com'
* 'cat_sat_regimen_fiscal_id'
* 'cat_sat_moneda_id'
* 'cat_sat_forma_pago_id'
* 'cat_sat_metodo_pago_id'
* 'cat_sat_uso_cfdi_id'
* 'com_tipo_cliente_id'
* 'cat_sat_tipo_persona_id'
* 'cp'

Validación de Existencia de Claves: Se utiliza la función validacion->valida_existencia_keys para verificar la existencia de las claves especificadas en el arreglo u objeto de entrada $registro_entrada.

Manejo de Errores: Si ocurre algún error durante la validación, se devuelve un mensaje de error indicando la razón del fallo.

Resultado: Si todas las claves especificadas existen en el arreglo u objeto de entrada, se devuelve true indicando que la validación fue exitosa.

### Ejemplos
```php
// Arreglo de entrada
$registro_entrada = [
    'rfc' => 'ABC123',
    'numero_exterior' => '123',
    'lada_com' => '123',
    'numero_com' => '456',
    'cat_sat_regimen_fiscal_id' => 1,
    'cat_sat_moneda_id' => 2,
    'cat_sat_forma_pago_id' => 3,
    'cat_sat_metodo_pago_id' => 4,
    'cat_sat_uso_cfdi_id' => 5,
    'com_tipo_cliente_id' => 6,
    'cat_sat_tipo_persona_id' => 7,
    'cp' => '12345'
];
// Llamada a la Función
$resultado = valida_existencia_keys_com($registro_entrada);

// Verificación del Resultado
if ($resultado === true) {
    echo "Todas las claves existen en el arreglo de entrada.\n";
} else {
    echo "Error al validar el arreglo de entrada:\n";
    print_r($resultado);
}
?>


```

### Código de la Función
```php
private function valida_existencia_keys_com(array|stdClass $registro_entrada): bool|array
    {
        $keys = array('rfc','numero_exterior','lada_com','numero_com', 'cat_sat_regimen_fiscal_id','cat_sat_moneda_id',
            'cat_sat_forma_pago_id','cat_sat_metodo_pago_id', 'cat_sat_uso_cfdi_id','com_tipo_cliente_id',
            'cat_sat_tipo_persona_id','cp');

        $valida = $this->validacion->valida_existencia_keys(keys: $keys,registro:  $registro_entrada);
        if(errores::$error){
            return $this->error->error(mensaje: 'Error al validar registro_entrada',data:  $valida);
        }
        return $valida;
    }
```