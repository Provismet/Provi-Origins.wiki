[Power Type](https://github.com/Provismet/Provi-Origins/wiki/Power-Types)

Performs an action every time the player gains an experience level.

Type ID: `proviorigins:action_on_gain_level`

| Note |
| :--- |
| In standard vanilla Minecraft only one level is gained at a time. If a player gains 30 levels worth of experience at once, then that is counted as 30 **separate** instances of gaining a level. The experience command is the only vanilla method of gaining multiple levels in a single instance. |
| Losing levels (such as from anvils) counts as a "gain" with a negative value. |

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `entity_action` | [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | | The action to execute from this entity. |
| `comparison` | [Comparison](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) | `">="` | How the amount of levels gained (in a single instance) should be compared. |
| `compare_to` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | `1` | The value to compare to. |

## Examples
```json
{
    "type": "proviorigins:action_on_gain_level",
    "entity_action": {
        "type": "origins:damage",
        "amount": 1,
        "damage_type": "minecraft:magic"
    }
}
```
This example makes the player take 0.5 hearts of damage every time they gain a level.