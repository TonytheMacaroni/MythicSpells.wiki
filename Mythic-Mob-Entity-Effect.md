[Source Code](https://github.com/TonytheMacaroni/MythicSpells/blob/main/src/main/java/com/tonythemacaroni/mythicspells/spelleffects/MythicMobEntityEffect.java)

```yml
effect: mythicmobentity
```



# Description:

Spawns a mythic mob entity.



# Configuration:

| Option | Description | Type | Default | Supports Expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `type` | The type of mythic mob to spawn | String | | `true` |
| `level` | Defines the level of the spawned mob. | Integer | `1` | `true` |
| `gravity` | Defines the entity's gravity state. | Boolean | `false` | `true` |
| `duration` | Defines how long (in ticks) until the entity is removed. | Integer | `0` | `true` |



# Example:

```yml
sludge-pile:
    spell-class: ".instant.ParticleProjectileSpell"
    projectile-velocity: 25
    effects:
        0:
            position: projectile
            effect: mythicmobentity
            type: AngrySludge

```
