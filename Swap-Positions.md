[Bientity Action Type](https://github.com/Provismet/Provi-Origins/wiki/Bientity-Action-Types)

Swaps the positions of two entities, optionally negative their velocities and fall damage.

Type ID: `proviorigins:swap_positions`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `reset_fall_height` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | `true` | Whether or not the fall height/damage of both entities should be reset when swapping their positions. |
| `reset_velocity` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | | Whether or not the velocities of both entities should be set to zero. |