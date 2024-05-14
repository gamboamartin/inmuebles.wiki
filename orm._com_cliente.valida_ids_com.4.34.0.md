## valida_ids_com

La función valida_ids_com se utiliza para validar los valores de ciertas claves en un arreglo o un objeto stdClass. Estas claves corresponden a identificadores (IDs) relacionados con datos comunes en un contexto específico.

### Signatura

```php
private function valida_ids_com(array|stdClass $registro_entrada): array
```
### Parámetros
- **$registro_entrada:** (array|stdClass) Este parámetro representa el arreglo o el objeto stdClass que contiene los datos a validar. Debe incluir las claves correspondientes a los identificadores que se desean validar.

### Retorna
- **Éxito**: (true)Si la validación se realiza correctamente, el array de retorno contendrá los valores validados de los identificadores.
  
- **Error**: (array) Si ocurre un error durante la validación, se retorna un array que contiene un mensaje de error detallado.





### Explicación Detallada
Validación de Parámetros:

Verifica que $registro_entrada sea un array o un objeto stdClass. Si no lo es, devuelve un mensaje de error.
Definición de Identificadores a Validar:

Define un array $keys que contiene los nombres de los identificadores que se deben validar.
Validación de los Identificadores:

Utiliza el servicio de validación para verificar la existencia de las claves especificadas en $keys dentro de $registro_entrada.
Manejo de Errores:

Si ocurre un error durante la validación, retorna un array con un mensaje de error detallado y datos relacionados con el error.
Retorno Exitoso:

Si la validación es exitosa, retorna un array con los identificadores validados en la forma clave-valor.

### Ejemplos
```php
<?php
$registro_entrada = [
    'cat_sat_forma_pago_id' => 1,
    'cat_sat_metodo_pago_id' => 2,
    // Otros identificadores...
];

// Llamada a la función valida_ids_com
$resultado_validacion = valida_ids_com($registro_entrada);

if (is_array($resultado_validacion)) {
    // Manejar el error
    echo "Error: " . $resultado_validacion['mensaje'];
} else {
    // Procesar los identificadores validados
    var_dump($resultado_validacion);
}
/*Este ejemplo muestra cómo utilizar la función valida_ids_com para validar un conjunto de identificadores. Dependiendo del resultado de la validación, se manejan los datos de acuerdo a lo que se necesite en la aplicación.*/
?>


```

### Código de la Función
```php
private function valida_ids_com(array|stdClass $registro_entrada): array
    {
        $keys = array('cat_sat_forma_pago_id','cat_sat_metodo_pago_id','cat_sat_moneda_id','cat_sat_regimen_fiscal_id',
            'cat_sat_tipo_persona_id', 'cat_sat_uso_cfdi_id','com_tipo_cliente_id', 'lada_com', 'numero_com');

        $valida = $this->validacion->valida_ids(keys: $keys,registro:  $registro_entrada);
        if(errores::$error){
            return $this->error->error(mensaje: 'Error al validar registro_entrada',data:  $valida);
        }
        return $valida;
    }
```