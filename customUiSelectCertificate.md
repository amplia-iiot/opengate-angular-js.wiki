The `customUiSelectCertificate` directive.

### Attributos
| opción | descripción | valor |
|---|---|---|
| `certificate ` |  Objeto dónde se mapea el valor  | variable |
| `identifier ` |  identificador del elemento. Este parámetro es opcional | String |
| `multiple ` |  Con valor `true` o `false`, según se quiera que sea de selección múltiple o simple  | boolean |
| `disabled ` |  Con valor `true` o `false`, según se quiera deshabilitar el combo | boolean |
| `required ` |  Con valor `true` o `false`, según se quiera que sea el campo obligatorio o no | boolean |
| `ng-required ` |  Con valor `true` o `false`, según se quiera que sea el campo obligatorio o no | boolean |
| `ng-model ` |  Objeto dónde se mapea el valor. Este parámetro es opcional  | variable |
| `label ` | Texto por defecto. Este parámetro es opcional | string |


### Eventos

| nombre del evento | descripción | ejemplo |
|---|---|---|
| `on-remove` | Se lanza cuando se elimina un elemento | `on-remove="someFunction($item, $model)"` |
| `on-select-item` | Se lanza cuando se selecciona un elemento  | `on-select-item="someFunction($item, $model)"` |