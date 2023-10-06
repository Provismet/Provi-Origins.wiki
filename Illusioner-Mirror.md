[Power Type](https://github.com/Provismet/Provi-Origins/wiki/Power-Types)

Creates illusionary copies of an entity, centred on their position. This is very similar to the [Illusioner](https://minecraft.wiki/w/Illusioner) mob.

Type ID: `proviorigins:illusioner_mirror`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `distance` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | | If `line` illusions are used then this is the distance between illusions/the user. If `spread` is used then this is the maximum distance from the user. |
| `layers` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | | The number of illusions to create. This is doubled when using `line`. |
| `illusion_spread` | [String](https://origins.readthedocs.io/en/latest/types/data_types/string/) | | Either `line` or `spread`. Controls whether to create illusions in a line or to randomly spread them from the user. |
| `resource` | [Resource Power Type](https://origins.readthedocs.io/en/latest/types/power_types/resource/) or [Cooldown Power Type](https://origins.readthedocs.io/en/latest/types/power_types/cooldown/) | _Optional_ | If present, the distance will be multiplied by the value of the resource. This allows the illusion distance to be variable. |

## Examples
```json
{
    "type": "origins:multiple",

    "internal_cooldown": {
        "type": "origins:cooldown",
        "cooldown": 160
    },

    "activate_skill": {
        "type": "origins:active_self",
        "key": {
            "key": "key.origins.primary_active"
        },
        "entity_action": {
            "type": "origins:trigger_cooldown",
            "power": "proviorigins:example_internal_cooldown"
        }
    },

    "illusion_spread": {
        "type": "proviorigins:illusioner_mirror",
        "distance": 0.0125,
        "illusion_spread": "line",
        "resource": "proviorigins:example_internal_cooldown",
        "layers": 2,
        "condition": {
            "type": "origins:resource",
            "resource": "proviorigins:example_internal_cooldown",
            "comparison": ">=",
            "compare_to": 1
        }
    }
}
```
This example creates 4 illusions (2 either side) of the user when the primary active key is pressed. The illusions will get closer to the user every tick, eventually _merging_ with the user and then disappearing.  
Note that inactive cooldowns have a value of 0 when read.