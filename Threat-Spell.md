[Source Code](https://github.com/tonythemacaroni/MythicSpells/blob/main/src/main/java/com/tonythemacaroni/mythicspells/spells/ThreatSpell.java)

## Description

Adds or removes threat to a mythic mob.

## Options

| Option | Description | Default |
| - | - | - |
| `threat` | Amount of threat to add or remove. | 0 |
| `power-affects-threat` | If `true`, `threat` is multiplied by power before applying. | `true` |

## Example

```yml
threat:
   spell-class: "com.tonythemacaroni.mythicspells.spells.ThreatSpell"
   threat: 10
```