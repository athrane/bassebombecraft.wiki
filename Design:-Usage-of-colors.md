Guideline for usage of colors in the mod.

# Guidelines

* White is for lightning
* Black is for pure evil stuff
* Red is for fire
* Purpose is for potion effects
* Blue is for water

## useful tool
[RGB color picker ](https://www.rapidtables.com/web/color/RGB_Color.html)

# Graphical effects
Graphical effects are implemented in the class `ClientGraphicalEffectRepository`.

List of effects:
* Electrocute - white to yellow: (1,1,1) -> (1,1,0)
* Projectile trail - blue: (0.5, 1, 1)  -> (0.5, 0.75, 1)
* Wildfire - red -> yellow: (1, 0.2, 0) -> (1,1,0)
* Contagion - purple: (1,0.25,1) -> (0.75,0, 0.75)  