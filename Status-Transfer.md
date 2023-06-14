[Bientity Action Type](https://origins.readthedocs.io/en/latest/types/bientity_action_types/)

Transfers status effects from the actor entity to the target entity. Optionally removing those status effects from the actor or modifying their efficacy on the target.

Type ID: `proviorigins:transfer_status`

| Note |
| :--- |
| The effect as it _currently_ exists on the actor is used for this action; for example if the actor is poisoned for 15 seconds, waits 5 seconds, then uses this action on the target: the action will only consider 10 seconds worth of poison to apply to the target. |

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `status_types` | [Array](https://origins.readthedocs.io/en/latest/types/data_types/array/) of [Strings](https://origins.readthedocs.io/en/latest/types/data_types/string/) | | Accepted types are `"beneficial"`, `"neutral"`, and `"harmful"`. Only types described in the array are considered by this action. |
| `cleanse_self` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | | Whether or not effects inflicted by this action should also be removed from the user. |
| `amplifier_multiplier` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | The amplifier of the effect given to the target is multiplied by this value. |
| `duration_multiplier` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | `1.0` | The duration of the effect given to the target is multiplied by this value. |

## Examples
```
{
    "type": "origins:action_on_hit",
    "bientity_action": {
        "type": "proviorigins:transfer_status",
        "status_types": ["harmful"],
        "cleanse_self": true,
        "amplifier_multiplier": 2,
        "duration_multiplier": 1.2
    },
    "damage_condition": {
        "type": "origins:name",
        "name": "player"
    }
}
```
This example will grant the player the ability to send all of their harmful effects (such as poison and wither) to a target that they hit. The effects given to the target are doubled in amplification and multiplied by 1.2 in remaining duration.  
If this player had 20 seconds of Poison II and hit another entity, then the player would lose the poison and the target would gain Poison IV for 24 seconds.