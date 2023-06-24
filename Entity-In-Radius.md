[Entity Condition Type](https://github.com/Provismet/Provi-Origins/wiki/Entity-Conditions)

Similar to [Block In Radius](https://origins.readthedocs.io/en/latest/types/entity_condition_types/block_in_radius/) but instead looks for nearby entities that fulfill a given condition.

Type ID: `proviorigins:entity_in_radius`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `entity_condition` | [Entity Condition Type](https://origins.readthedocs.io/en/latest/types/entity_condition_types/) | | The condition to check on entities within radius. |
| `radius` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | | The radius to search around this entity. |
| `include_self` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `true` | Whether or not this entity should be included in the search results. |
| `comparison` | [Comparison](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) | `">="` | How the amount of entities within the specified radius which fulfills the specified entity condition type should be compared to the specified value. |
| `compare_to` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | `1` | The value to compare to. |

## Examples
```json
"entity_condition": {
    "type": "proviorigins:entity_in_radius",
    "radius": 12,
    "entity_condition": {
        "type": "origins:entity_type",
        "entity_type": "minecraft:zombie"
    },
    "compare_to": 3
}
```
This example will return true if there are 3 or more zombies within 12 blocks of the player.