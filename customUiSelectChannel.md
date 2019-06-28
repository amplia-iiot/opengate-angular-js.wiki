The `customUiSelectChannel` directive.

### Attributos
| opción | descripción | valor |
|---|---|---|
| `channel ` |  Objeto dónde se mapea el valor  | variable |
| `identifier ` |  identificador del elemento. Este parámetro es opcional | String |
| `multiple ` |  Con valor `true` o `false`, según se quiera que sea de selección múltiple o simple  | boolean |
| `ng-required ` | Con valor `true` o `false`, según se quiera que sea el campo obligatorio o no  | boolean |
| `label ` | Texto por defecto. Este parámetro es opcional | string |
| `actions ` | Acciones asociadas al combo. Este parámetro es opcional | Debe recibir un objeto que contenga los campos indicados mas abajo|
| `specific-type ` | parámetro opcional que añade un filtro adicional por specific type. Actualmente device, asset y subscription | string |
| `ng-model ` | Model. Este parámetro es opcional | string |




### Eventos

| nombre del evento | descripción | ejemplo |
|---|---|---|
| `on-remove` | Se lanza cuando se elimina un elemento | `on-remove="someFunction($item, $model)"` |
| `on-select-item` | Se lanza cuando se selecciona un elemento  | `on-select-item="someFunction($item, $model)"` |
