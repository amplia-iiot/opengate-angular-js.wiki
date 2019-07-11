The `customUiSelectAsset` directive.

### Attributos
| opción | descripción | valor |
|---|---|---|
| `asset ` |  Objeto dónde se mapea el valor  | variable |
| `identifier ` |  identificador del elemento. Este parámetro es opcional | String |
| `multiple ` |  Con valor `true` o `false`, según se quiera que sea de selección múltiple o simple  | boolean |
| `required ` |  Con valor `true` o `false`, según se quiera que sea el campo obligatorio o no | boolean |
| `ng-multiple ` |   Con valor `true` o `false`, según se quiera que sea de selección múltiple o simple  | boolean |
| `ng-required ` | Con valor `true` o `false`, según se quiera que sea el campo obligatorio o no  | boolean |
| `placeholder ` | Texto por defecto cuando no hay elemento seleccionado. Este parámetro es opcional | string |
| `label ` | Texto por defecto. Este parámetro es opcional | string |
| `actions ` | Acciones asociadas al combo. Este parámetro es opcional | Debe recibir un objeto que contenga los campos indicados mas abajo|
| `specific-type ` | parámetro opcional que añade un filtro adicional por specific type. Actualmente device, asset y subscription | string |
| `ng-model ` | Model. Este parámetro es opcional | string |
| `organization ` | Nombre de la organización de la que se quieren recuperar las areas. Este parámetro es opcional | string |
| `full-info ` |  Con valor `true` o `false`, según se quiera traer toda la información dle dispositivo o solo la básica Este parámetro es opcional | boolean |
| `oql ` | Filtro en formato oql que se quiere pasar al combo. Este parámetro es opcional | string |
| `quick-search-fields ` | Valor opcional para modificar el filtro rápido por el que se filtar. Este parámetro es opcional | boolean |
| `exact-search ` | Con valor `true` o `false`, cambia los `like` de la búsqueda por `eq`. Este parámetro es opcional | boolean |
| `specific-type-search-fields ` | Valor opcional para modificar el filtro por el que se busca el campo specificType. Este parámetro es opcional | string |
| `disable-default-sorted ` | Con valor `true` o `false`, , según se quiera habilitar , según se quiera habilitar caseSensitive, Este parámetro es opcional | boolean |
| `disable-case-sensitive ` | Con valor `true` o `false`, según se quiera habilitar caseSensitive. Este parámetro es opcional | boolean |
| `force-filter ` | Con valor `true` o `false`, sirve para no carga la información por defecto, si no forzarla cuando se escriba algo en el combo. Este parámetro es opcional | boolean |
| `ui-select-match-class ` | Pendiente. Este parámetro es opcional | string |
| `ui-select-match-fields ` | Se define un objeto con los valores que se quieren ver. Este parámetro es opcional | string |


### Eventos

| nombre del evento | descripción | ejemplo |
|---|---|---|
| `on-remove` | Se lanza cuando se elimina un elemento | `on-remove="someFunction($item, $model)"` |
| `on-select-item` | Se lanza cuando se selecciona un elemento  | `on-select-item="someFunction($item, $model)"` |

#### actions

```
{
	actions: [{
			type: 'create',
			title: 'my_create_title',
			icon: 'my_create_icon'
		}, {
			type: 'operation',
			operation: 'REFRES_PRESENCE',
			title: 'my_operation_title',
			icon: 'my_opreation_icon'
		}
	]
}
```


#### uiSelectMatchFields



```
'uiSelectMatchFields': {
                                        'extra': {
                                            'ISSUE_WIWI.LABEL.MSISDN': 'provision.device.communicationModules[*].subscription.mobile.msisdn',
                                            'ISSUE_WIWI.LABEL.CUPS': 'provision.device.related',
                                            'ISSUE_WIWI.LABEL.VOICE': 'provision.device.communicationModules[*].subscription.mobile.voice.msisdn'
                                        }
                                    }
```

```
exact-search: true

force-filter:true
```