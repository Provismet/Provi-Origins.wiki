[Power Type](https://github.com/Provismet/Provi-Origins/wiki/Power-Types)

Prevents the entity from breathing and damages them with a custom damage type after running out of air.

Type ID: `proviorigins:prevent_breathing`

| Note |
| :--- |
| _Damage Sources_ have been deprecated as of 1.19.4, this power requires a [_Damage Type_](https://minecraft.fandom.com/wiki/Damage_type) instead. |

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `damage_type` | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | | The damage type to use when the entity runs out of air. |
| `respect_water_breathing` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | `true` | If true then the entity will not lose air while they have the water breathing effect. |

## Example
```json
{
    "type": "proviorigins:prevent_breathing",
    "damage_type": "proviorigins:bad_dimension",
    "condition": {
        "type": "origins:dimension",
        "dimension": "the_nether"
    }
}
```
This example will prevent the player from breathing in the Nether.