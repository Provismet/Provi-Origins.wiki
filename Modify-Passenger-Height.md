[Power Type](https://github.com/Provismet/Provi-Origins/wiki/Power-Types)

Creates a y-axis offset for passengers of the entity that owns the power. Effectively shifting the passenger either up or down.

Type ID: `proviorigins:modify_passenger_height`

## Fields
| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `offset_add` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.0` | The distance that the passenger should be shifted by. |
| `offset_multiply` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | Passenger distance scaling based on the height of this entity. |

The passenger offset is calcuated as:  
`passenger_offset = entity.height * 0.75 * offset_multiply + offset_add`


## Examples
```json
{
    "type": "proviorigins:modify_passenger_height",
    "offset_multiply": 1.6
}
```
This example would push any passenger of the player up by 0.9 blocks, placing them above the head.