# `spell`

Makes the casting mob cast a MagicSpells spell.

## Options

| Attribute | Aliases | Description | Default |
| - | - | - | - |
| spell | s | Spell to cast. Follows the [subspell format](https://forum.magicspells.dev/index.php?p=/discussion/30/cast-arguments-modes-delays-power). | |
| castasowner| cao | If `true`, the owner of the casting mob is used as the caster for `spell`. | `false` |
| castasparent| cap | If `true`, the parent of the casting mob is used as the caster for `spell`. | `false` |
| passpower| pp | If `true`, the power used to cast the subspell is the same as the mechanic's power, instead of a power of `1`. | `true` |
| passtargeting | pt | If `true`, the `spell`'s `can-target` list is modified to allow any mobs targeted by the mechanic to be casted upon. | `true` |
| requiretarget | rt | If `true`, the mechanic must be casted with a targeted entity or location. By default `true` if the mechanic has targeters, and `false` otherwise. | |

## Examples

### Targeted Message

Spell:
```yml
message:
   spell-class: ".targeted.DummySpell"
   str-cast-target: "<yellow>You've been messaged!</yellow>"
```

Mob:
```yml
Messager:
   Type: ARMOR_STAND
   Display: "<yellow>Messager</yellow>"
   Skills:
      - spell{s=message(mode=full)} @trigger ~onDamaged
```

### Spell Effects
Spell:
```yml
crit:
   spell-class: ".instant.DummySpell"
   effects:
      crit:
         position: caster
         effect: particles
         particle-name: "%arg:1:cloud%"
         height-offset: 1
         count: 20
```

Mob:
```yml
TestMob:
   Type: ARMOR_STAND
   Display: "<green>Test Mob</green>"
   Skills:
      - spell{s="crit(delay=5;args=["crit_magic"])"} ~onDamaged
```