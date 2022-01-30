# Introduction
This page document the registration of objects in the modd.

# Registration of particles
Particles are registered using a `DeferredRegister`. 

## Registration of particles using deferred register
The deferred register is defined in the class `RegisteredParticles`.
The class is used for definition of particles.
Particles are a client side thing only and control of the class loading should only be triggered when the deferred registry is initiated from the main mod class. The deferred initialisation is done at server and client (?!):

```
public class RegisteredParticles {
  public static final DeferredRegister<ParticleType<?>> PARTICLES = new DeferredRegister<>(PARTICLE_TYPES, MODID);

  public static final RegistryObject<BasicParticleType> LIGHTNING_PARTICLE = 
    PARTICLES.register(LightningParticle.NAME.toLowerCase(), ()-> new BasicParticleType(true));	
}
```

The actual registration is initiated from the main mod class:
```
public class BassebombeCraft {

  public BassebombeCraft() {
    try {
      EVENT_BUS.register(this);
      loadConfig();
    } catch (ExceptionInInitializerError e) {
      reportAndLogException(e);
      throw e;
    } catch (Exception e) {
      reportAndLogException(e);
      throw e;
    }

    IEventBus modEventBus = FMLJavaModLoadingContext.get().getModEventBus();
    modEventBus.addListener(clientSetupEventHandler);

    // do deferred registration of objects
    PARTICLE_REGISTRY.register(modEventBus);
    CONTAINER_REGISTRY.register(modEventBus);
    ITEMS_REGISTRY.register(modEventBus);
    SOUNDS_REGISTRY.register(modEventBus);
    EFFECT_REGISTRY.register(modEventBus);
    POTION_REGISTRY.register(modEventBus);    
  }
}
```

## Definition of particle type using registry object
A `RegistryObject` is defined for each particle in the class `RegisteredParticles`:

```
public class RegisteredParticles {
  public static final DeferredRegister<ParticleType<?>> PARTICLES = new DeferredRegister<>(PARTICLE_TYPES, MODID);

  public static final RegistryObject<BasicParticleType> LIGHTNING_PARTICLE = 
    PARTICLES.register(LightningParticle.NAME.toLowerCase(), ()-> new BasicParticleType(true));	
}
```

## Implementation of particle factory
A particle is implemented by sub classing `SpriteTexturedParticle` (along with a texture file and its textures).
As part of the particle implementation it implements a factory class for creation of particle instances:

```
public class LightningParticle extends SpriteTexturedParticle {

  ...

  public static class Factory implements IParticleFactory<BasicParticleType> {
    IAnimatedSprite spriteSet;

    public Factory(IAnimatedSprite spriteSet) {
      this.spriteSet = spriteSet;
    }

    @Override
    public Particle makeParticle(BasicParticleType typeIn, World world, double x, double y, double z, double xSpeed, double ySpeed, double zSpeed) {
      LightningParticle particle = new LightningParticle(world, x, y, z, xSpeed, ySpeed, zSpeed);
      particle.setColor(1.0f, 1.0f, 1.0f);
      particle.selectSpriteRandomly(spriteSet);
      return particle;
    }

  }
} 
```

## Registration of the particle factory
The event handler `ParticleFactoryRegistryEventHandler` listens for the `ParticleFactoryRegisterEvent` on the mod event bus.
The event handler registers the particle factories:

```
@Mod.EventBusSubscriber(value = Dist.CLIENT, bus = Mod.EventBusSubscriber.Bus.MOD)
public class ParticleFactoryRegistryEventHandler {

@SubscribeEvent
  public static void handleParticleFactoryRegisterEvent(ParticleFactoryRegisterEvent event) {
    ParticleManager particles = Minecraft.getInstance().particles;
    particles.registerFactory(LIGHTNING_PARTICLE.get(), sprite -> new LightningParticle.Factory(sprite));
  }
}
```

# Registration of containers
Containers are registered using a `DeferredRegister`. 

## Registration of containers using deferred register
The deferred register is defined in the class `RegisteredContainers`.
The class is used for definition of containers.
Particles are used at client and server.
The deferred registry is initiated from the main mod class, see registration of particles for initialisation in the main mod class.
```
public class RegisteredContainers {

  public static final DeferredRegister<ContainerType<?>> CONTAINER_REGISTRY = new DeferredRegister<>(CONTAINERS, MODID);

  public static final RegistryObject<ContainerType<CompositeMagicItemContainer>> COMPOSITE_ITEM_COMTAINER = CONTAINER_REGISTRY
    .register(CompositeMagicItemContainer.NAME.toLowerCase(),
      () -> IForgeContainerType.create(CompositeMagicItemContainer::new));
}
```

# Registration of items
Items are registered using a `DeferredRegister`. 

## Registration of items using deferred register
The deferred register is defined in the class `RegisteredItems`.
The class is used for definition of items.
Items are used at client and server.
The deferred registry is initiated from the main mod class. 

# Registration of sounds 
Sounds are registered using a `DeferredRegister`. 

## Registration of sounds using deferred register
The deferred register is defined in the class `RegisteredSounds`.
The class is used for definition of sounds.
Sounds are used at client and server.
The deferred registry is initiated from the main mod class. 

# Registration of effects 
Effects are registered using a `DeferredRegister`. 

## Registration of effects using deferred register
The deferred register is defined in the class `RegisteredEffects`.
The class is used for definition of effects.
Effects are used at client and server.
The deferred registry is initiated from the main mod class. 

# Registration of potions
Potions are registered using a `DeferredRegister`. 

## Registration of potions using deferred register
The deferred register is defined in the class `RegisteredPotions`.
The class is used for definition of potions.
Potions are used at client and server.
The deferred registry is initiated from the main mod class. 

# Registration of entities (projectiles)
Entities are registered using a `DeferredRegister`. 
Currently only projectiles is the only kind of entities implemented in the mod.

## Registration of entities using deferred register
The deferred register is defined in the class `RegisteredEntityTypes`.
The class is used for definition of entities, i.e. projectiles.
Projectiles are used at client and server.
The deferred registry is initiated from the main mod class. 

TODO: Implementation of this is defined by [Issue #902](https://github.com/athrane/bassebombecraft/issues/902)

# Registration of custom entity attributes 
Attributes are registered using a `DeferredRegister`. 

## Registration of attributes using deferred register
The deferred register is defined in the class `RegisteredAttributes`.
The class is used for definition of custom entity attributes.
Attributes are used at client and server.
The deferred registry is initiated from the main mod class. 

A custom entity attribute must also be added to all vanilla entities in the event handler `EntityAttributeEventHandler`.

The event handler `EntityAttributeEventHandler` listens for the `EntityAttributeModificationEvent` on the mod event bus.

