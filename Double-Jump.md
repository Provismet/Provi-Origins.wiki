[Entity Action Type](https://github.com/Provismet/Provi-Origins/wiki/Entity-Action-Types)

Adds velocity to the y-axis. This action is _almost_ equivalent to using the [Add Velocity](https://origins.readthedocs.io/en/latest/types/entity_action_types/add_velocity/) action. However, it only _sets_ the y-axis velocity and does not change velocity on the x-axis or z-axis; this action is ideal for double jumps that don't break your momentum (the standard kind found in other games).

Type ID: `proviorigins:double_jump`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `velocity` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | | How much velocity to set the y-axis to. |
| `client` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | `true` | Should the action execute on the server. |
| `server` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | `true` | Should the action execute on the client. |
| `reset_fall_height` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | `true` | Determines whether the action will reset the fall height of the entity. |

## Examples
```json
"entity_action": {
    "type": "proviorigins:double_jump",
    "velocity": 0.42,
}
```
This example will send the player upwards with the same velocity as a standard jump.