[Power Type](https://github.com/Provismet/Provi-Origins/wiki/Power-Types)

Performs an action every time the player gains experience points.

Type ID: `proviorigins:action_on_gain_experience`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `entity_action` | [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | | The action to execute from this entity. |
| `comparison` | [Comparison](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) | `">="` | How the amount of experience gained (in a single instance) should be compared. |
| `compare_to` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | `1` | The value to compare to. |

## Examples
```json
{
    "type": "proviorigins:action_on_gain_experience",
    "entity_action": {
        "type": "origins:damage",
        "amount": 1,
        "damage_type": "minecraft:magic"
    }
}
```
This example makes the player take 0.5 hearts of damage every time they gain experience (once per experience orb).