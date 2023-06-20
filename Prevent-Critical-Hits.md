[Power Type](https://github.com/Provismet/Provi-Origins/wiki/Power-Types)

Prevents the player from performing critical hits. Hitting an entity whilst falling will instead do regular damage.

Type ID: `proviorigins:prevent_critical_hits`

| Note |
| :--- |
| This power prevents critical hits entirely. Thus it will suppress the `proviorigins:action_on_critical_hit` power type. |

## Fields
_This power has no special fields, it **does** accept conditions however._

## Examples
```json
{
    "type": "proviorigins:prevent_critical_hits"
}
```