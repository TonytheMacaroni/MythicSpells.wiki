[Source Code](https://github.com/TonytheMacaroni/MythicSpells/blob/main/src/main/java/com/tonythemacaroni/mythicspells/spells/CastSkillSpell.java)

> This spell extends its options from [Instant Spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/Instant-Spell).
```yml
spell-class: "com.tonythemacaroni.mythicspells.spells.CastSkillSpell"
```



# [`targeting` cast argument values](https://github.com/TheComputerGeek2/MagicSpells/wiki/Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `true` |
| `entity_from_location` | `true` |



# Description

Casts a MythicMobs skill.



# Configuration:

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `skill` | The MythicMobs skill to cast. | String | | `true` |
| `targeted` | If `true`, depending on `require-entity-target` and `point-blank`, the skill will target an entity or location. If `false`, the skill will be casted without an entity or location target. | Boolean | `true` | `true` |
| `require-entity-target` | If `true`, the skill will be cast with an entity target. | Boolean | `false` | `true` |
| `point-blank` | If `true` and `require-entity-target: false`, the skill will target the initial location of the caster. | Boolean | `false` | `true` |
| `pass-power` | If `true`, the power of this spell will be passed as the power of the casted skill. | Boolean | `true` | `true` |
| `y-offset` | A vertical offset applied when targeting a location. | Double | 0 | `true` |



# Example

```yml
# MythicMobs/Mobs/ExampleMobs.yml

SkeletalMinion:
  Type: SKELETON
  Display: "<dark_green>Skeletal Minion</dark_green>"
  Health: 10
  Damage: 2
  Options:
    MovementSpeed: 0.1

# MythicMobs/Skills/ExampleSkills.yml

SummonSkeletons:
  Skills:
  - summon{mob=SkeletalMinion;amount=2;radius=2;yRadius=1}
  - delay 8
  - summon{mob=SkeletalMinion;amount=2;radius=2;yRadius=1}
  - delay 8
  - summon{mob=SkeletalMinion;amount=2;radius=2;yRadius=1}
```

```yml
summon-skeletons:
    spell-class: "com.tonythemacaroni.mythicspells.spells.CastSkillSpell"
    skill: SummonSkeletons
```
