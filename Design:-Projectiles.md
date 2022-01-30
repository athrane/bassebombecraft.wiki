
# Projectiles 
This pages documents the implementation of projectiles in the mod.

Projectiles are implemented in these packages:

bassebombecraft.event.projectile
* EntityTypeRegistryEventHandler - Event handler for registration of entity types (projectiles).
* RegisteredEntityTypes - Object holders for registered entity types. Entity types are registered in EntityTypeRegistryEventHandler.
* ProjectileModifierEventHandler - Event handler for projectile modifier updates for composite items. The handler executes events SERVER side.
