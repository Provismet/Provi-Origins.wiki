[Entity Action Type](https://github.com/Provismet/Provi-Origins/wiki/Entity-Action-Types)

Fires a raycast from the entity's looking direction and then teleports the entity to the block that it hits.

Type ID: `proviorigins:raycast_teleport`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `distance` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | | The maximum distance of the raycast. |
| `destination` | [String](https://origins.readthedocs.io/en/latest/types/data_types/string/) | | Either `"direct"` or `"on_top"`. Controls where the entity should be placed relative to the block hit by the raycast. |
| `allow_water` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | `false` | Only applies if `destination` is set to `"on_top"`. Determines whether or not the entity is allowed to teleport into water. |
| `allow_lava` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | `false` | Only applies if `destination` is set to `"on_top"`. Determines whether or not the entity is allowed to teleport into lava. |
| `shape_type` | [Shape Type](https://origins.readthedocs.io/en/latest/misc/extras/shape_types/) | `"outline"` | Determines how the raycast interacts with shapes. |
| `fluid_handling` | [Fluid Handling](https://origins.readthedocs.io/en/latest/misc/extras/fluid_handling/) | `"any"` | Determines how the raycast interacts with fluids. |
| `success_action` | [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | _Optional_ | An action to execute on the entity after the raycast has hit a block and the entity teleported. |
| `miss_action` | [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | _Optional_ | An action to execute on the entity if the raycast fails to hit a block or if the entity fails to teleport. |