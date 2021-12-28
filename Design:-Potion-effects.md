
# Registration of potion effects
See the [Registration page](https://github.com/athrane/bassebombecraft/wiki/Design:-Registration) for info about registration of potion effects.
Custom attributes are defined in the class `RegisteredEffects` where the effects are registered using a deferred register.

# Accessing potion effects 
The class `PotionUtils` contains methods for working with potions..

## Using operators to work with effects
The operator [AddEffect2](https://github.com/athrane/bassebombecraft/wiki/Design:-Operator-framework#addeffect2) 
supports adding a potion effect to an entity. 

The operator [CloneEffect2](https://github.com/athrane/bassebombecraft/wiki/Design:-Operator-framework#cloneeffect2) 
supports cloning a potion effect to a target entity. 

The operator AddEffectAtClient2 supports adding a potion effect to an entity client side. 

The operator RemoveEffectAtClient2 supports removing a potion effect from an entity client side. 
