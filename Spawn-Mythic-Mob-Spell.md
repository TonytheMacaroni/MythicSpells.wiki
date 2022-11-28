[Source Code](https://github.com/tonythemacaroni/MythicSpells/blob/main/src/main/java/com/tonythemacaroni/mythicspells/spells/SpawnMythicMobSpell.java)

## Description

Spawns a mythic mob.

## Options

| Option | Description | Default |
| - | - | - |
| `type` | Type of mythic mob to spawn. | |
| `y-offset` | Height offset when spawning mob | `1` |
| `level` | Mob level of the spawned mythic mob. | `1` |
| `power-affects-level` | If `true`, `level` is multiplied by power before spawning. | `true` |
| `point-blank` | If `true`, the mythic mob will be spawned directly on top of the caster instead of their targeted block. | `false` |
| `spawn-in-air` | If `false`, the mythic mob will not be spawned in the air. Applies only if `point-blank: false`. | `false` |
| `owned` | If `true`, the spawned mythic mob will have the caster set as their owner. Tameable entities will also be automatically tamed. | `false` |
| `tamed` | If `true`, the spawned mythic mob will have the caster as their tamer, if they are tameable. | `false` |
| `spell-on-spawn` | Spell to cast when the mythic mob is spawned. If applicable, the spawned mob will be passed as the target to the spell | |
| `str-cant-spawn` | Message to be sent when the mythic mob cannot be spawned due to an invalid `type`. | |

## Example

```yml
spawn:
   spell-class: "com.tonythemacaroni.mythicspells.spells.SpawnMythicMobSpell"
   type: "IronGiant"
   owned: true
```
