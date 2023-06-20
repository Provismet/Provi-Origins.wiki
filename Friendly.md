[Bientity Condition Type](https://github.com/Provismet/Provi-Origins/wiki/Bientity-Condition-Types)

Checks whether two entities are friendly towards each other.

In order, this condition checks the following:
* Are the entities attacking each other?
* Does the [Teammate](https://github.com/Provismet/Provi-Origins/wiki/Teammate) return true for them?
* Is either entity tamed by the other?
* Is one entity hostile and the other not hostile?
* Do both entities lack scoreboard teams?

Type ID: `proviorigins:friendly`

## Fields
_None_

## Examples
```json
"bientity_condition": {
    "type": "proviorigins:friendly"
}
```