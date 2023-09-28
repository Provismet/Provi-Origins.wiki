[Bientity Condition Type](https://github.com/Provismet/Provi-Origins/wiki/Bientity-Condition-Types)

Checks whether the actor can see the target's eyes or feet.

Type ID: `proviorigins:can_see_any`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `shape_type` | [Shape Type](https://origins.readthedocs.io/en/latest/types/data_types/shape_type/) | `"visual"` | Determines how the raycast will handle blocks. |
| `fluid_handling` | [Fluid Handling](https://origins.readthedocs.io/en/latest/types/data_types/fluid_handling/) | `"none"` | Determines how the raycast will handle fluids. |

## Examples
```json
"bientity_condition": {
    "type": "proviorigins:can_see_any",
    "shape_type": "collider",
    "fluid_handling": "none"
}
```
Checks if the actor has a *traversable* view of the target.