The `customUiSelectDatastream` directive.

### Attributos
| opción | descripción | valor |
|---|---|---|
| `datastream ` |  Objeto dónde se mapea el valor  | variable |
| `multiple ` |  Con valor `true` o `false`, según se quiera que sea de selección múltiple o simple  | boolean |
| `required ` |  Con valor `true` o `false`, según se quiera que sea el campo obligatorio o no | boolean |
| `ng-multiple ` |   Con valor `true` o `false`, según se quiera que sea de selección múltiple o simple  | boolean |
| `ng-required ` | Con valor `true` o `false`, según se quiera que sea el campo obligatorio o no  | boolean |
| `placeholder ` | Texto por defecto cuando no hay elemento seleccionado. Este parámetro es opcional | string |
| `label ` | Texto por defecto. Este parámetro es opcional | string |
| `ng-model ` | Model. Este parámetro es opcional | string |
| `organization ` | Nombre de la organización de la que se quieren recuperar las areas. Este parámetro es opcional | string |
| `resource-types ` | ResourceTypes por el que se quieran buscar los datastreams. Este parámetro es opcional | string |


### Eventos

| nombre del evento | descripción | ejemplo |
|---|---|---|
| `on-remove` | Se lanza cuando se elimina un elemento | `on-remove="someFunction($item, $model)"` |
| `on-select-item` | Se lanza cuando se selecciona un elemento  | `on-select-item="someFunction($item, $model)"` |
| `post-filter ` | Evento post filter. Este parámetro es opcional | string |

### post-filter

```
post-filter="datastreamsSelectPostFilter"
```


```
$scope.datastreamsSelectPostFilter = function(obj) {
        if (!obj || !obj.schema || !obj.schema["$ref"] || obj.schema["$ref"] !== "og_basic_types.json#/definitions/location") {
            return false;
        } else {
            return true;
        }
    };`
```