[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Performs a bientity action on the closest eligible entity. The entity using this action is the **actor** and the found entity is the **target**.

Type ID: `proviorigins:closest_bientity`

## Fields
| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| `distance` | [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/) | | The maximum radius to scan for entities. |
| `bientity_action` | [Bientity Action Type](https://origins.readthedocs.io/en/latest/types/bientity_action_types/) | | The bientity action to execute. |
| `bientity_condition` | [Bientity Condition Type](https://origins.readthedocs.io/en/latest/types/bientity_condition_types/) | | Only pairings that fulfil this condition are considered. |