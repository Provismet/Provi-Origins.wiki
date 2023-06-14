[Power Type](https://origins.readthedocs.io/en/latest/types/power_types/)

Grants the entity an emissive texture similar to Allays and Glow Squids. The emissive light level is the **minimum** light that the entity will appear at.

Type ID: `proviorigins:emissive`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `light` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | | The minimum light level that the entity can appear as. (Maximum of 15 and minimum of 0.) |

## Examples
```
{
    "type": "proviorigins:emissive",
    "light": 15
}
```
Will make the player always appear at maximum brightness.