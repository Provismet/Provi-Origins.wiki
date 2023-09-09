[Entity Action Type](https://github.com/Provismet/Provi-Origins/wiki/Entity-Action-Types)

Sets the maximum lifetime of a Clone or Minion entity.

Type ID: `proviorigins:set_summon_max_life_ticks`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `amount` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | | The new max lifetime of the entity. |

## Examples
```json
"entity_action": {
    "type": "proviorigins:set_summon_max_life_ticks",
    "amount": -1
}
```
Sets the max lifetime to -1, this makes the entity ignore the max lifetime.