## init_retorno

Esta función pública se encarga de inicializar y obtener los datos necesarios para un retorno de información, incluyendo la obtención del siguiente ID y la inicialización de una vista.



### Signatura

```php

final public function init_retorno(): array|stdClass

```
### Parámetros
**Sin parametros**

### Retorna
* **array|stdClass**:  Un objeto que contiene el ID siguiente y la vista inicializada, o un mensaje de error si ocurre algún problema durante el proceso.


### Explicación Detallada
Obtención del ID siguiente: Se llama a la función id_retorno() para obtener el ID siguiente. Si se produce un error durante este proceso, se devuelve un mensaje de error.

Inicialización de la vista: Se llama a la función init_alta_bd() del objeto actions para inicializar la vista correspondiente. Si se produce un error durante este proceso, se devuelve un mensaje de error.

Creación del objeto de datos: Se crea un objeto stdClass que contiene el ID siguiente y la vista inicializada.

Retorno de datos o mensaje de error: Finalmente, se devuelve el objeto de datos si el proceso se realizó correctamente, o un mensaje de error si ocurrió algún problema durante el proceso.

### Ejemplos
```php
// Ejemplo: Inicializar retorno de información
$resultado_init = init_retorno();
if (is_object($resultado_init)) {
    // Usar el objeto de datos inicializado
    echo "ID siguiente: $resultado_init->id_retorno";
    echo "Siguiente vista: $resultado_init->siguiente_view";
} else {
    // Manejar el mensaje de error
    echo "Error: $resultado_init";
}


```

### Código de la Función
```php
final public function init_retorno(): array|stdClass
    {
        $id_retorno = $this->id_retorno();
        if(errores::$error){
            return $this->error->error(mensaje: 'Error al obtener id siguiente', data: $id_retorno);
        }
        $siguiente_view = (new actions())->init_alta_bd();
        if(errores::$error){
            return $this->error->error(mensaje: 'Error al obtener siguiente view', data: $siguiente_view);
        }
        $data = new stdClass();

        $data->id_retorno = $id_retorno;
        $data->siguiente_view = $siguiente_view;
        return $data;

    }
```