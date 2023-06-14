[Entity Action Type](https://origins.readthedocs.io/en/latest/types/bientity_condition_types/)

Finds the farthest away entity within a given range and then performs a bientity. The entity using this action is **actor** and the found entity is the **target**.

Type ID: `proviorigins:farthest_bientity`

| Note |
| :--- |
| The search area for this action is a bounding box centred on the user. The distance from the user to any side of the box is the `distance` variable. Note that the corners of the bounding box are included in the search but exceed the `distance` value. |

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `distance` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | | The maximum radius to scan for entities. |
| `bientity_action` | [Bientity Action Type](https://origins.readthedocs.io/en/latest/types/bientity_action_types/) | | The bientity action to execute. |
| `bientity_condition` | [Bientity Condition Type](https://origins.readthedocs.io/en/latest/types/bientity_condition_types/) | | Only pairings that fulfil this condition are considered. |