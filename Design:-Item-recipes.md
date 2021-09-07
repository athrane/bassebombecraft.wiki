
# Rules for recipes



## Projectile Modifier Item
A _projectile modifier item_ (PMI) is a composite item.

The recipe should consist of:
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

## Book

If a book is using a feature which also exists as a _projectile modifier item_ (PMI) 
then the book should include the PMI in the recipe.

Example:
```
{
"type": "minecraft:crafting_shapeless",
  "ingredients": [
    { "item": "minecraft:book" },
    { "item": "bassebombecraft:spawnlavablockprojectilemodifieritem" }
  ],
  "result": { "item": "bassebombecraft:spawnsquidbook" }
}
```
