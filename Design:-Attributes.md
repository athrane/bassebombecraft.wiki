

# Registration of custom attributes
A custom entity attribute is a an attribute defined by the mod.

See the [Registration page](https://github.com/athrane/bassebombecraft/wiki/Design:-Registration) for info about registration of custom entity attributes. Custom attributes are defined in the class `RegisteredAttributes` where the attributes are registered using a deferred register.

# Registered custom attributes
These attributes are registered (and assigned to all entities):

* IS_DECOY_ATTRIBUTE
* RESPAWN_ATTRIBUTE
* IS_RESPAWNED_ATTRIBUTE

## IS_DECOY_ATTRIBUTE 
Implemented as a double with range [0..1] but acts a boolean value. Default value is 0.

Value is set to 1 in the operator `SpawnDecoy2` to indicate entity is a decoy.

Renderer class `DecoyRenderer` renders entity as a decoy if attribute is set (== 1).

## RESPAWN_ATTRIBUTE
Implemented as a double with range [0..1] but acts a boolean value. Default value is 0.

Value is set to 1 in the class `RespawnIdolInventoryItem` to indicate entity should respawn when killed.

Event handler `RespawnEventHandler` executes operator `Respawn2` if value is set (== 1).

## IS_RESPAWNED_ATTRIBUTE
Implemented as a double with range [0..1] but acts a boolean value. Default value is 0.

Value is set to 1 in the class `Respawn2` to indicate entity is a respawned entity.

Renderer class `RespawnedRenderer` renders entity as a respawn if attribute is set (== 1).

# Assignment of custom attributes
Custom attributes are assigned to all vanilla entities by the event handler `EntityAttributeEventHandler` consuming the `EntityAttributeModificationEvent` event. The purpose of the event is to add attributes to existing entity types.

# Assignment of vanilla attributes
Certain vanilla attributes are assigned to certain vanilla entities to support some mod functionality. These vanilla attributes are assigned by the event handler `EntityAttributeEventHandler` consuming the `EntityAttributeModificationEvent` event. 

These attributes are assigned:
* `ATTACK_DAMAGE` is assigned to `PigEntity` in the `SpawnWarPig2` operator to support a more aggressive attack value. 
* `ATTACK_DAMAGE` is assigned to `ParrotEntity` in the `SpawnAngryParrots` operator to support a more aggressive attack value. 


# Accessing attributes
The class `EntityUtils` contains methods accessing and settings entity attributes.

## Using operators to access attributes
The operator [SetEntityAttribute2](https://github.com/athrane/bassebombecraft/wiki/Design:-Operator-framework#setentityattribute2) 
supports settings the value of an existing entity attribute. 
The attribute must have been defined as an mutable attribute on an entity in order for the value assignment to work.