[Power Type](https://github.com/Provismet/Provi-Origins/wiki/Power-Types)

Creates a y-axis offset for passengers of the entity that owns the power. Effectively shifting the passenger either up or down.

Type ID: `proviorigins:modify_passenger_height`

## Fields
| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `offset` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | | The distance that the passenger should be shifted by. |

## Examples
```json
{
    "type": "proviorigins:modify_passenger_height",
    "offset": 0.9
}
```
This example would push any passenger of the player up by 0.9 blocks, placing them above the head.