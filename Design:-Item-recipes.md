
# Rules for recipes



## Projectile Modifier Item
A _projectile modifier item_ (PMI) is a composite item.

The recipes should consist of:
* A valuable item, i.e. a minecraft:prismarine_crystals
* A cheap item, e.g. minecraft:ink_sac

Example:

```
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    { "item": "minecraft:prismarine_crystals" },		
    { "item": "minecraft:ink_sac" }
  ],
  "result": { "item": "bassebombecraft:spawnsquidprojectilemodifieritem" }
}
```

spawnsquidprojectilemodifieritem