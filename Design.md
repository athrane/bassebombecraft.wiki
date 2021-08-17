
# Client code
All client code is located in the packages `bassebombecraft.client.*`

## Usage of the @OnlyIn(Dist.CLIENT) annotation
The annotation isn't used to scrub client classes from the server. This is handled through controlled class loading.

The annotation is only used in items in the `addInformation(..)` method.
See issue #748 for additional info.

## Usage of the @Mod.EventBusSubscriber(Dist.CLIENT) annotation
The annotation is used to limit registration of certain event handlers to its designated side.

# Proxyies for client and server
Proxies are separated by physical side (i.e. the value of FMLEnvironment.dist).

## ClientProxy
A proxy `ClientProxy` is implemented for the physical client.

FMLEnvironment.dist=CLIENT
Is used by configurations: 1+2

## ServerProxy
A proxy `ServerProxy` is implemented for the physical server.

FMLEnvironment.dist=DEDICATED_SERVER
Is used by configurations: 3

## Registration of client rendering classes

The method `Proxy.setupClientSideRendering(..)` defines a method for registration of client renderers.

The method throws an exception if it is invoked in the class `ServerProxy`.

The `ClientProxy.setupClientSideRendering(..)` implements registration of client renderers. 

Example:

```
@Override
public void setupClientSideRendering() throws UnsupportedOperationException {

  ...
  EVENT_BUS.addListener(DecoyRenderer::handleRenderLivingEventPre);
}
```

# Registration

## Registration of particles

Particles are registered using a `DeferredRegister`. 

### Registration of particles using deferred register
The deferred register is defined in the class `RegisteredParticles`.
The class is used for definition of particles.
Particles are a client side thing only and control of the class loading should only be triggered when the deferred registry is initiated from the main mod class. The deferred initialisation is delegated to the (client) proxy:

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
    
    // do deferred registration of particles
    proxy.doDeferredRegistration(modEventBus);
  }
}
```

Implementation of the actual registration in the client proxy:
```
public class ClientProxy implements Proxy {

  @Override
  public void doDeferredRegistration(IEventBus modEventBus) {
    ...
    PARTICLES.register(modEventBus);
  }
```

### Definition of particle type using registry object
A `RegistryObject` is defined for each particle in the class `RegisteredParticles`:

```
public class RegisteredParticles {
  public static final DeferredRegister<ParticleType<?>> PARTICLES = new DeferredRegister<>(PARTICLE_TYPES, MODID);

  public static final RegistryObject<BasicParticleType> LIGHTNING_PARTICLE = 
    PARTICLES.register(LightningParticle.NAME.toLowerCase(), ()-> new BasicParticleType(true));	
}
```

### Implementation of particle factory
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

### Registration of the particle factory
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

## Registration of containers
Containers are registered using a `DeferredRegister`. 

### Registration of containers using deferred register
The deferred register is defined in the class `RegisteredContainers`.
The class is used for definition of containers.
Particles are used at client and server.
The deferred registry is initiated from the main mod class. 
The deferred initialisation is delegated to both (client and server) proxies:

```
public class RegisteredContainers {

  public static final DeferredRegister<ContainerType<?>> CONTAINER_REGISTRY = new DeferredRegister<>(CONTAINERS, MODID);

  public static final RegistryObject<ContainerType<CompositeMagicItemContainer>> COMPOSITE_ITEM_COMTAINER = CONTAINER_REGISTRY
    .register(CompositeMagicItemContainer.NAME.toLowerCase(),
      () -> IForgeContainerType.create(CompositeMagicItemContainer::new));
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
    proxy.doDeferredRegistration(modEventBus);
  }
}
```

Implementation of the actual registration in the client proxy:
```
public class ClientProxy implements Proxy {

  @Override
  public void doDeferredRegistration(IEventBus modEventBus) {
    ...
    CONTAINER_REGISTRY.register(modEventBus);
  }
```

Implementation of the actual registration in the server proxy:
```
public class ServerProxy implements Proxy {

  @Override
  public void doDeferredRegistration(IEventBus modEventBus) {
    CONTAINER_REGISTRY.register(modEventBus);
  }
```

## Registration of items
Items are registered using a `DeferredRegister`. 

### Registration of items using deferred register
The deferred register is defined in the class `RegisteredItems`.
The class is used for definition of items.
Items are used at client and server.
The deferred registry is initiated from the main mod class. 

## Registration of Sounds 
Sounds are registered using a `DeferredRegister`. 

### Registration of sounds using deferred register
The deferred register is defined in the class `RegisteredSounds`.
The class is used for definition of sounds.
Sounds are used at client and server.
The deferred registry is initiated from the main mod class. 

## Registration of effects 
Effects are registered using a `DeferredRegister`. 

### Registration of effects using deferred register
The deferred register is defined in the class `RegisteredEffects`.
The class is used for definition of effects.
Effects are used at client and server.
The deferred registry is initiated from the main mod class. 

## Registration of potions
Potions are registered using a `DeferredRegister`. 

### Registration of potions using deferred register
The deferred register is defined in the class `RegisteredPotions`.
The class is used for definition of potions.
Potions are used at client and server.
The deferred registry is initiated from the main mod class. 


# Item with GUI containers

## The CompositeMagicItem item
The item `CompositeMagicItem` implements a GUI container for storage of composite magic items.
When the user right-click + SHIFT then the item opens the GUI:
```
@Override
public ActionResult<ItemStack> onItemRightClick(World world, PlayerEntity player, Hand hand) {
  ...
  // handle GUI, exit if GUI was opened
  if (openGUI(player, hand)) {
    return new ActionResult<ItemStack>(ActionResultType.SUCCESS, player.getHeldItem(hand));
  }
  ...
}
```

When the GUI is opened it is invoked with a `CompositeMagicItemContainerProvider`:
```
boolean openGUI(PlayerEntity player, Hand hand) {
  ...
  CompositeMagicItemContainerProvider provider = new CompositeMagicItemContainerProvider(itemStack);		
  NetworkHooks.openGui((ServerPlayerEntity) player, provider);
  return true;
}
```

## CompositeMagicItemContainerProvider
Factory for creation of server container instance. 

The factory implements the `INamedContainerProvider` interface and exposes the factory method `createMenu(..)` for creation of a server container instance:
```
public class CompositeMagicItemContainerProvider implements INamedContainerProvider {
	
  ItemStack compositeItemStack;

  public CompositeMagicItemContainerProvider(ItemStack compositeItemStack) {
    this.compositeItemStack = compositeItemStack;
  }

  @Override
  public Container createMenu(int id, PlayerInventory inventory, PlayerEntity player) {
    return new CompositeMagicItemContainer(id, inventory, 
      new CompositeMagicItemItemStackHandler(COMPOSITE_MAX_SIZE), compositeItemStack);
  }
}
```

## CompositeMagicItemContainer 
Container implementation for `CompositeMagicItem`.
Subclass of the `Container ` class.
The class defines two constructors, one for client side usage and one for server side usage.

The client side constructor implementation looks like:
```
  public CompositeMagicItemContainer(int id, PlayerInventory inventory, PacketBuffer extraData) {
    this(id, inventory, new CompositeMagicItemItemStackHandler(COMPOSITE_MAX_SIZE) ,ItemStack.EMPTY);
}
```
On the client side there is no parent ItemStack to communicate with, so a dummy inventory is used.
The extra data from the server isn't used.

The client side constructor is invoked from the registry object (used for deferred registration):
```
public class RegisteredContainers {
  public static final RegistryObject<ContainerType<CompositeMagicItemContainer>> COMPOSITE_ITEM_COMTAINER = CONTAINER_REGISTRY
    .register(CompositeMagicItemContainer.NAME.toLowerCase(),
      () -> IForgeContainerType.create(CompositeMagicItemContainer::new));
```

The server side constructor implementation looks like:
```
  public CompositeMagicItemContainer(int id, PlayerInventory inventory, ItemStackHandler compositeItemInventory, ItemStack compositeItem) {
    super(COMPOSITE_ITEM_COMTAINER.get(), id);
    this.itemStackBeingHeld = compositeItem;
    this.inventory = inventory;
    this.compositeItemInventory = compositeItemInventory;

    addCompositeSlots();
    addHotBarSlots();
    addPlayerInventorySlots();
  }
```

## CompositeMagicItemItemStackHandler
Subclass of `ItemStackHandler` which enforces addition of composite items only to the composite item configuration/sequence in the `CompositeMagicItemContainer`.

## CompositeMagicItemScreen
Client side GUI for the composite magic item `CompositeMagicItem`.
Subclass of the `ContainerScreen` class.
Renders GUI for the item.

## CompositeMagicItemCapabilityProvider
Implementation of capabilities supported by `CompositeMagicItem`.
The provider only supports one capability ITEM_HANDLER for storing the'CompositeMagicItemItemStackHandler' used to store composite items.

# Event handlers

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

## IncreaseSizeEffectEventHandler (logical server)
Class `bassebombecraft.event.potion.IncreaseSizeEffectEventHandler` 
implements logic for the increase size potion effect.
When `PotionExpiryEvent` is received at server side then the removal of the effect is sync'ed to the client side.

The `PotionExpiryEvent` is used to update the handler.

The handler only executes update logic if the event is received at the logical server.

## ParticleRenderingEventHandler (client)
Class `bassebombecraft.client.event.particle.ParticleRenderingEventHandler` 
implements spawning of particles in the world.

Is registered as client side only, using the `@Mod.EventBusSubscriber(Dist.CLIENT)` annotation.

The `RenderWorldLastEvent` is used to update the handler.

## ProcessBlockDirectivesEventHandler (logical server)
Class `bassebombecraft.event.block.ProcessBlockDirectivesEventHandler` 
implements processing of BlockDirectives and spawning of particles.

The `ServerTickEvent` is used to update the handler.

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

# Repositories
Information about which repositories are supported at the different configuration of physical/logical client and physical/logical server (originally defined in issue #714). 

## Minecraft configurations
Minecraft comes in three configurations that that the concept of sides supports:

### Configuration 1: Physical client in multiplayer
Physical client contains: Logical client 

World values for Logical client :
- (Field for logical side, is logical client) world.isRemote = true
- (Field for physical side) FMLEnvironment.dist=CLIENT

### Configuration 2: Physical client in singleplayer
Physical client contains: Logical client and Logical server.

World values for Logical client :
- (Field for logical side, is logical client) world.isRemote = true
- (Field for physical side) FMLEnvironment.dist=CLIENT

World values for Logical server:
- (Field for logical side, is logical client) world.isRemote = false
- (Field for physical side) FMLEnvironment.dist=CLIENT

### Configuration 3: Physical server in multiplayer
Physical server contains: Logical server.

World values for Logical server:
- (Field for logical side, is logical client) world.isRemote = false
- (Field for physical side) FMLEnvironment.dist=DEDICATED_SERVER

## Availability of repositories

###  NetworkChannelHelper
Used to send network packages from logical server til logical client(s).
Is used by configurations: 2,3 (i.e. when world.isRemote = false).

Is available in:
- ServerProxy 
- ClientProxy (if world.isRemote = false)

One instances of the helper is implemented.
One for the logical server.

The `Proxy` supports `getNetworkChannel()` to access the helper for the logical server. 


### BlockDirectivesRepository
Used to process blocks.
Is used by configurations: 2,3 (i.e. when world.isRemote = false).

Is available in:
- ServerProxy 
- ClientProxy (if world.isRemote = false)

One instances of the repository is implemented.
One for the logical server.
The repository is updated by the `ProcessBlockDirectivesEventHandler` for the logical server.

The `Proxy` supports `getServerBlockDirectivesRepository()` to access the repository for the logical server. 

### TemporaryBlockRepository
Used to process temporary blocks.
Is used by configurations: 2,3 (i.e. when world.isRemote = false).

Is available in:
- ServerProxy 
- ClientProxy (if world.isRemote = false)

One instances of the repository is implemented.
One for the logical server.
The repository is updated by the `TemporaryBlockEventHandler` for the logical server.

The `Proxy` supports `getServerTemporaryBlockDirectivesRepository()` to access the repository for the logical server. 

### CharmedMobsRepository
Two implementations of the repository:
* ServerCharmedMobsRepository 
* ClientCharmedMobsRepository

#### ServerCharmedMobsRepository
Used to to store state about charmed mobs
Is used by configurations: 2,3 (i.e. when world.isRemote = false).

Is available in:
- ServerProxy 
- ClientProxy (if world.isRemote = false)

One instance of the repository is implemented.
One for the logical server.

The `Proxy` supports `getServerCharmedMobsRepository()` to access the repository for the logical server.

The repository uses the server duration repository as backend.

#### ClientCharmedMobsRepository
Used to store a bit information about charmed mobs to support rendering in the HUD item.
Is used by configurations: 1,2 (i.e. when FMLEnvironment.dist=CLIENT)

Is available in:
- ClientProxy (if world.isRemote = true)

One instances of the repository is implemented.
One for the logical client.

The `Proxy` supports `getClientCharmedMobsRepository()` to access the repository for the logical client. 

The repository uses the client duration repository as backend.

### DurationRepository
Used to store and calculate the expiry of state.
Is used by configurations: 1,2,3.

Is available in:
- ServerProxy 
- ClientProxy 

Two instances of the repository is implemented.
One for the logical server and one for the logical client.
Two instances are implemented in order to use Forge `TickEvent` sub classes to trigger updates.
In configuration 2, both repositories are used within the physical client.
The repository is updated by the client `DurationEventHandler` for the logical client.
The repository is updated by the server `DurationEventHandler` for the logical server.

The `Proxy` supports:
* `getServerDurationRepository()` to access the repository for the logical server. 
* `getClientDurationRepository()` to access the repository for the logical client. 

### ParticleRenderingRepository
Used to store particles to be rendered by the client.
Is used by configurations: 1,2 (i.e. when FMLEnvironment.dist=CLIENT).

Is available in:
- ClientProxy 

One instance of the repository is implemented.
One for the logical client.
The repository is updated by the client `ParticleRenderingEventHandler` for the logical client.

The `Proxy` supports `getClientParticleRenderingRepository()` to access the repository for the logical client. 

The repository uses the client duration repository as backend.

### FrequencyRepository
Used to calculate timing for when a task should be done.
Is used by configurations: 1,2,3.

Is available in:
- ServerProxy 
- ClientProxy 

Two instances of the repository is implemented.
One for the logical server and one for the logical client.
Two instances are implemented in order to use Forge `TickEvent` sub classes to trigger updates.
In configuration 2, both repositories are used within the physical client.
The repository is updated by the client `FrequencyEventHandler` for the logical client.
The repository is updated by the server `FrequencyEventHandler` for the logical server.

The `Proxy` supports:
* `getServerFrequencyRepository()` to access the repository for the logical server. 
* `getClientFrequencyRepository()` to access the repository for the logical client. 

### MobCommanderRepository
Used to store commander state.
Is used by configurations: 2,3 (i.e. when world.isRemote = false)
Is available in:
- ServerProxy 
- ClientProxy (throws exception if at logical client, i.e. world.isRemote = false)

One instances of the repository is implemented.
One for the logical server.

The repository is updated by the ..... TODO...

The `Proxy` supports `getServerMobCommanderRepository()` to access the repository for the logical server. 

TODO: See #745 for current lack of rendering in commit fa08adb.

### TargetRepository
Used to store targeted entities.
Is used by configurations: 2,3 (i.e. when world.isRemote = false).

Is available in:
- ServerProxy 
- ClientProxy (if world.isRemote = false)

One instances of the repository is implemented.
One for the logical server.
The repository is updated by the server `TargetEventHandler` for the logical server.

The `Proxy` supports `getServerTargetRepository()` to access the repository for the logical server. 

TODO: See #XXXX for current lack of rendering in commit fa08adb.

### TeamRepository
Used to store team members.
Is used by configurations: 2,3 (i.e. when world.isRemote = false).

Is available in:
- ServerProxy 
- ClientProxy (if world.isRemote = false)

One instances of the repository is implemented.
One for the logical server.
The repository is updated by the server `TeamEventHandler` for the logical server.

The `Proxy` supports `getServerTeamRepository()` to access the repository for the logical server. 

TODO: See #746 for current lack of rendering in commit dc158e9.
