[Bientity Action Type](https://github.com/Provismet/Provi-Origins/wiki/Bientity-Action-Types)

Renders a beam of particles starting at the actor and ending at the target.

Type ID: `proviorigins:particle_beam`

## Fields
| Fields | Type | Default | Description |
| :----- | :--- | :------ | :---------- |
| `particle` | [Particle Effect](https://origins.readthedocs.io/en/latest/types/data_types/particle_effect/) | | The particle effect to create. |
| `step` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | | The distance between each particle. |
| `speed` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.0` | The speed of the particles spawned. |
| `count` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | `1` | The number of particles to spawn per step. |
| `actor_offset_y` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.0` | This offset is applied to the y-coordinate of the starting position. |
| `target_offset_y` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `0.0` | This offset is applied to the y-coordinate of the starting position. |

## Examples
```json
"bientity_action": {
    "type": "proviorigins:particle_beam",
    "step": 0.5,
    "actor_offset_y": 1.25,
    "target_offset_y": 1.25,
    "particle": {
        "type": "minecraft:dust",
        "params": "0.0 0.3 0.7 1"
    }
}
```
Spawns a line of blue dust particles between the actor's and the target's torsos.