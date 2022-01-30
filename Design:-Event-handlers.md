# Introduction
This page documents the event handlers implemented in the mod.

# Entity event handlers
Event handlers to support logic for entities.

## EntityAttributeEventHandler (logical server)
Class `bassebombecraft.event.entity.attribute.EntityAttributeEventHandler` 
implements addition/registration of custom entity attributes to all entities. 
The added attributes are registered in the class `RegisteredAttributes`. 

The `EntityAttributeModificationEvent` is used to register the attributes with the entities.

The `EntityAttributeModificationEvent` event is handled by the mod event bus, so the event handler is registered 
with the mod event bus.

## CharmedMobEventHandler (logical server)
Class `bassebombecraft.event.charm.CharmedMobEventHandler` 
implements management charmed mobs:
* removal on death 
* rendering of particles 

The `LivingUpdateEvent` is used to update the handler for particles.
The `LivingDeathEvent` is used to update the handler for removal on death.

The handler only executes update logic if the event is received at the logical server.

## DecreaseSizeEffectEventHandler (logical server)
Class `bassebombecraft.event.potion.DecreaseSizeEffectEventHandler` 
implements logic for the decrease size potion effect.
When `PotionExpiryEvent` is received at server side then the removal of the effect is sync'ed to the client side.

The `PotionExpiryEvent` is used to update the handler.

The handler only executes update logic if the event is received at the logical server.

## IncreaseSizeEffectEventHandler (logical server)
Class `bassebombecraft.event.potion.IncreaseSizeEffectEventHandler` 
implements logic for the increase size potion effect.
When `PotionExpiryEvent` is received at server side then the removal of the effect is sync'ed to the client side.

The `PotionExpiryEvent` is used to update the handler.

The handler only executes update logic if the event is received at the logical server.

## ReceiveAggroEffectHandler (logical server)
Class `bassebombecraft.event.potion.ReceiveAggroEffectHandler` 
implements logic for the receive aggro potion effect.
When `PotionExpiryEvent` is received at server side then the entity is killed if it is a decoy.

The `PotionExpiryEvent` is used to update the handler.

The handler only executes update logic if the event is received at the logical server.

## ReflectEffectEventHandler (logical server)
Class `bassebombecraft.event.potion.ReflectEffectEventHandler` 
implements logic for the reflect potion effect.
When `LivingDamageEvent` is received at server side then damage is reflected to attacker.

The `LivingDamageEvent` is used to update the handler.

The handler only executes update logic if the event is received at the logical server.

## RespawnEventHandler (logical server)
Class `bassebombecraft.event.item.RespawnEventHandler` 
implements logic for the `RespawnIdolInventoryItem` which respawns any number of instances of a tagged and dead entity.

The `LivingDeathEvent` is used to update the handler.

The handler only executes update logic if the event is received at the logical server.

# Repository event handlers
Event handlers to support logic for mod repositories.

## DurationEventHandler (client)
Class `bassebombecraft.client.event.duration.DurationEventHandler` 
implements update of the client duration repository.

Is registered as client side only, using the `@Mod.EventBusSubscriber(Dist.CLIENT)` annotation.

The `ClientTickEvent` is used to update the handler.

## DurationEventHandler (logical server)
Class `bassebombecraft.event.duration.DurationEventHandler` 
implements update of the server duration repository.

The `ServerTickEvent` is used to update the handler.

## FrequencyEventHandler (client)
Class `bassebombecraft.client.event.frequency.FrequencyEventHandler` 
implements update of the client frequency repository.

Is registered as client side only, using the `@Mod.EventBusSubscriber(Dist.CLIENT)` annotation.

The `ClientTickEvent` is used to update the handler.

## FrequencyEventHandler (logical server)
Class `bassebombecraft.event.frequency.FrequencyEventHandler` 
implements update of the server frequency repository.

The `ServerTickEvent` is used to update the handler.

# Rendering event handlers
Event handlers to support rendering in the client.

## ParticleRenderingEventHandler (client)
Class `bassebombecraft.client.event.particle.ParticleRenderingEventHandler` 
implements spawning of particles in the world.

Is registered as client side only, using the `@Mod.EventBusSubscriber(Dist.CLIENT)` annotation.

The `RenderWorldLastEvent` is used to update the handler.

## ProcessBlockDirectivesEventHandler (logical server)
Class `bassebombecraft.event.block.ProcessBlockDirectivesEventHandler` 
implements processing of BlockDirectives and spawning of particles.

The `ServerTickEvent` is used to update the handler.


## TemporaryBlockEventHandler (logical server)
Class `bassebombecraft.event.block.temporary.TemporaryBlockEventHandler` 
implements processing of temporary BlockDirectives.

The `ServerTickEvent` is used to update the handler.

## TargetEventHandler (logical server)
Class `bassebombecraft.event.entity.target.TargetEventHandler` 
implements management of targeted mobs:
* removal on death 
* clearing of the repository if the dead entity is a player (i.e. commander).
* add entity as commander target if it attacks a player
* add and removal of commanders

The `LivingDeathEvent` is used to update the handler for removal on death (of both entity and commander).
The `AttackEntityEvent` is used to update the handler for addition of target.
The `PlayerLoggedInEvent` is used to update the handler for addition of commander.
The `PlayerLoggedOutEvent` is used to update the handler for removal of commander.

The handler only executes update logic if the event is received at the logical server.

## TeamEventHandler (logical server)
Class `bassebombecraft.event.entity.team.TeamEventHandler` 
implements management of team membership:
* removal on death 
* disbanding of team if the dead entity is a player (i.e. commander).
* creation of team 
* disbanding of team 

The `LivingDeathEvent` is used to update the handler for removal on death and disbanding of team if entity is a commander
The `PlayerLoggedInEvent` is used to update the handler for creation of team.
The `PlayerLoggedOutEvent` is used to update the handler for disbanding of team.

The handler only executes update logic if the event is received at the logical server.

## ParticleFactoryRegistryEventHandler
Class `bassebombecraft.client.event.particle.ParticleFactoryRegistryEventHandler` 
implement registration of particle factories.

The `ParticleFactoryRegisterEvent` is used to register the particle factories.
