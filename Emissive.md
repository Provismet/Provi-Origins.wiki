[Power Type](https://github.com/Provismet/Provi-Origins/wiki/Power-Types)

Grants the entity an emissive texture similar to Allays and Glow Squids. The emissive light level is the **minimum** light that the entity will appear at.

Type ID: `proviorigins:emissive`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `light` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | | The minimum light level that the entity can appear as. (Maximum of 15 and minimum of 0.) |
| `dynamic_light` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | `0` | Grants the Player, Clone, or Minion dynamic lighting with this strength (0 - 15). (Requires [LambDynamicLights](https://github.com/LambdAurora/LambDynamicLights).)

## Examples
```json
{
    "type": "proviorigins:emissive",
    "light": 15
}
```
Will make the player always appear at maximum brightness.