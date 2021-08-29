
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
