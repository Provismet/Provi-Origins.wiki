[Bientity Condition Type](https://github.com/Provismet/Provi-Origins/wiki/Bientity-Condition-Types)

Checks whether two entities are friendly towards each other.

In order, this condition checks the following:
* Are the entities attacking each other?
    * returns `false`
* Does the [Teammate](https://github.com/Provismet/Provi-Origins/wiki/Teammate) condition return true for them?
    * returns `true`
* Is either entity tamed by the other?
    * returns `true`
* Is one entity hostile and the other not hostile?
    * returns `false`
* Do both entities lack scoreboard teams?
    * returns `true`

Type ID: `proviorigins:friendly`

## Fields
_None_

## Examples
```json
"bientity_condition": {
    "type": "proviorigins:friendly"
}
```