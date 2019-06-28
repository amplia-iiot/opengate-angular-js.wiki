The `customUiSelectArea` directive.

### Attributos
| opción | descripción | valor |
|---|---|---|
| `area ` |  Objeto dónde se mapea el valor  | variable |
| `multiple ` |  Con valor `true` o `false`, según se quiera que sea de selección múltiple o simple  | boolean |
| `required ` |  Con valor `true` o `false`, según se quiera que sea el campo obligatorio o no | boolean |
| `organization ` | Nombre de la organización de la que se quieren recuperar las areas. Este parámetro es opcional | string |

### Eventos

| nombre del evento | descripción | ejemplo |
|---|---|---|
| `on-remove` | Se lanza cuando se elimina un elemento | `on-remove="someFunction($item, $model)"` |
| `on-select-item` | Se lanza cuando se selecciona un elemento  | `on-select-item="someFunction($item, $model)"` |