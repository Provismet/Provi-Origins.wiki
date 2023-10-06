[Power Type](https://github.com/Provismet/Provi-Origins/wiki/Power-Types)

Modifies the strength of the pulsing visual effect caused by [darkness](https://minecraft.fandom.com/wiki/Darkness).

Type ID: `proviorigins:modify_darkness_pulse`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `multiplier` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | Applied first, the darkness modifer is multiplied by this value. |
| `addition` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0` | Applied second, this value is added to the darkness modifier. |

The darkness modifier is calculated as:  
`darknessModifier = darknessModifier * multiplier + addition`

## Examples
```json
{
    "type": "proviorigins:modify_darkness_pulse",
    "multiplier": 0
}
```
This power removed the pulsing effect of darkness.