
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

