
The page describes the rules used to construct item recipes.

# Projectile modifier item (PMI)
A _projectile modifier item_ (PMI) is a composite item.

The recipe should consist of:
* A valuable item, i.e. a `minecraft:prismarine_crystals`
* A cheap item, e.g. `minecraft:ink_sac`

Example for `bassebombecraft:spawnsquidprojectilemodifieritem`:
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

# Book

If a book is using a feature which also exists as a _projectile modifier item_ (PMI) 
then the book should include the PMI in the recipe. The recipe should then consist of:
* A book item, i.e. `minecraft:book`
* A PMI item for the feature used by the book, e.g. `bassebombecraft:spawnsquidprojectilemodifieritem`

Example for `bassebombecraft:spawnsquidbook`:
```
{
"type": "minecraft:crafting_shapeless",
  "ingredients": [
    { "item": "minecraft:book" },
    { "item": "bassebombecraft:spawnsquidprojectilemodifieritem" }
  ],
  "result": { "item": "bassebombecraft:spawnsquidbook" }
}
```
