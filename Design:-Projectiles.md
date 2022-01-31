
# Introdution
This pages documents the implementation of projectiles in the mod.

# Entities
A projectile is implemented as an entity in the package `bassebombecraft.entity.projectile`.

For composite items the class `GenericCompositeProjectileEntity` is a central base class for implementation of projectiles.
Most (all) other projectile implementations inherit from this class. 

The class contains logic to process composite modifiers when the projectile is updated server side.

The class contains rendering logic to when the projectile is updated client side.

# Registration of entities
Projectiles are implemented as entities.
See the [Registration page](https://github.com/athrane/bassebombecraft/wiki/Design:-Registration#registration-of-entities)
for information about registration of entities in the class `RegisteredEntities`.

TODO: rewrite below...

Projectiles are implemented in these packages:

### bassebombecraft.event.projectile
Classes for registration of entities and entity events:
* ProjectileModifierEventHandler - Event handler for projectile modifier updates for composite items. The handler executes events SERVER side.

TODO: Document on event handler pages

### bassebombecraft.client.rendering.entity
Classes for rendering entities, including projectiles

* GenericCompositeProjectileEntityRenderer - Client side renderer for generic projectiles `GenericCompositeProjectileEntity`. This is a abstract super class for actual renderer implementations.
* CircleProjectileEntityRenderer - Client side renderer for projectile `CircleProjectileEntity`. Extends `GenericCompositeProjectileEntityRenderer`.
* EggProjectileEntityRenderer - Client side renderer for projectile `EggProjectileEntity`.
* LightningProjectileEntityRenderer - Client side renderer for projectile `LightningProjectileEntity`.
* LlamaProjectileEntityRenderer - Client side renderer for projectile `LlamaProjectileEntity`.

TODO: Document on rendering page [Design: Rendering](https://github.com/athrane/bassebombecraft/wiki/Design:-Rendering)


### bassebombecraft.item.composite.projectile
Classes for defining projectile item in inventory as an composite item.

### bassebombecraft.operator.projectile
Classes which implements operators which shoots projectiles.

### bassebombecraft.projectile.action
deprecated classes 

## ClientProxy
The projectile renderer class is registered in the `ClientProxy`:

registerEntityRenderingHandler(EGG_PROJECTILE.get(), EggProjectileEntityRenderer::new);
registerEntityRenderingHandler(LLAMA_PROJECTILE.get(), LlamaProjectileEntityRenderer::new);
registerEntityRenderingHandler(LIGHTNING_PROJECTILE.get(), LightningProjectileEntityRenderer::new);
