[Entity Action Type](https://github.com/Provismet/Provi-Origins/wiki/Entity-Action-Types)

Adds velocity to the y-axis. This action is _almost_ equivalent to using the [Add Velocity](https://origins.readthedocs.io/en/latest/types/entity_action_types/add_velocity/) action. However, it only _sets_ the y-axis velocity and does not change velocity on the x-axis or z-axis.

Type ID: `proviorigins:double_jump`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `height` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | | How much velocity to set the y-axis to. |