The `customUiSelectArea` directive.

### Attributes
| option | description | value |
|---|---|---|
| `multiple ` | Lock a choice in the multi-select selected options | boolean |
| `required ` | Lock a choice in the multi-select selected options | boolean |
| `organization ` | Lock a choice in the multi-select selected options | string |

### Events

| event name | description | example |
|---|---|---|
| `on-remove` | Occurs when an item was removed | `on-remove="someFunction($item, $model)"` |
| `on-select-item` | Occurs when an item was selected | `on-select-item="someFunction($item, $model)"` |