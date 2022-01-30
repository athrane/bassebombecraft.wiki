
# Projectiles 
This pages documents the implementation of projectiles in the mod.

Projectiles are implemented in these packages:

bassebombecraft.event.projectile
* EntityTypeRegistryEventHandler - Event handler for registration of entity types (projectiles).
* RegisteredEntityTypes - Object holders for registered entity types. Entity types are registered in `EntityTypeRegistryEventHandler`.
* ProjectileModifierEventHandler - Event handler for projectile modifier updates for composite items. The handler executes events SERVER side.

TODO: Document event handler pages
TODO: Document Registration page.

bassebombecraft.client.rendering.entity
* GenericCompositeProjectileEntityRenderer - Client side renderer for generic projectiles `GenericCompositeProjectileEntity`. This is a abstract super class for actual renderer implementations.
* CircleProjectileEntityRenderer - Client side renderer for projectile `CircleProjectileEntity`. Extends `GenericCompositeProjectileEntityRenderer`.
* EggProjectileEntityRenderer - Client side renderer for projectile `EggProjectileEntity`.
* LightningProjectileEntityRenderer - Client side renderer for projectile `LightningProjectileEntity`.
* LlamaProjectileEntityRenderer - Client side renderer for projectile `LlamaProjectileEntity`.

TODO: Document on rendering page [Design: Rendering](https://github.com/athrane/bassebombecraft/wiki/Design:-Rendering)

