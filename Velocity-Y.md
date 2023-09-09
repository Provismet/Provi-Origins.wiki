[Entity Condition Type](https://github.com/Provismet/Provi-Origins/wiki/Entity-Conditions)

Checks the Y components of an entity's velocity.

Type ID: `proviorigins:velocity_y`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `comparison` | [Comparison](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) | | The comparison operation to use. |
| `compare_to` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | | The value to compare to. |

## Examples
```json
"entity_condition": {
    "type": "proviorigins:velocity_y",
    "comparison": "<",
    "compare_to": 0
}
```
Checks if the entity is currently falling.