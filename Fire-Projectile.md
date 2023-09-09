[Bientity Action](https://github.com/Provismet/Provi-Origins/wiki/Bientity-Action-Types)

A bientity version of the [Fire Projectile](https://origins.readthedocs.io/en/latest/types/entity_action_types/fire_projectile/) entity action. The entity with the power is the **actor** and fires a projectile at the target.

Type ID: `proviorigins:fire_projectile`

## Fields
| Fields | Type | Default | Description |
| :----- | :--- | :------ | :---------- |
| `entity_type` | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | | The entity to be launched at the target. |
| `divergence` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | Determines how much the projectile or entity that will be launched is affected by random spread. |
| `speed` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.5` | The speed of the projectile or entity. |
| `count` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | `1.0` | The number of entities to spawn. |
| `tag` | [NBT](https://origins.readthedocs.io/en/latest/types/data_types/nbt/) | *Optional* | This NBT data is applied to the entity/projectile when it is spawned. |
| `projectile_action` | [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | *Optional* | The action to be applied to the projectile/entity when it is spawned. |

## Examples
```json
"bientity_action": {
    "type": "proviorigins:fire_projectile",
    "entity_type": "minecraft:arrow",
    "speed": 1.5
}
```
This action fires an arrow at the target with a speed of 1.5 (similar to Skeleton arrow speed).