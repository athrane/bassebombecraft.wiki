
# Client code
All client code is located in the packages `bassebombecraft.client.*`

## Usage of the @OnlyIn(Dist.CLIENT) annotation
The annotation isn't to scrub client classes from the server. This is handled through controlled class loading.

The annotation is only used in items in the `addInformation(..)` method.
See issue #748 for additional info.

# Sided proxyies
A proxy `ServerProxy` is implemented for the physical server.
A proxy `ClientProxy` is implemented for the physical client.

## Registration of client rendering classes

The method `Proxy.setupClientSideRendering(..)` defines a method for registration of client renderers.

The method throws an exception if invoke in the class `ServerProxy`.

The `ClientProxy.setupClientSideRendering(..)` implements registration of client renderers. 
Example:
`@Override
public void setupClientSideRendering() throws UnsupportedOperationException {
  ...
  EVENT_BUS.addListener(DecoyRenderer::handleRenderLivingEventPre);
}`

# Repositories
Information about which repositories are supported at the different configuration of physical/logical client and physical/logical server (originally defined in issue #714). Availability of repositories:

###  NetworkChannelHelper
Used to send network packages from logical server til logical client(s).
Is used by configurations: 2,3 (i.e. when world.isRemote = false)
Is available by:
- ServerProxy 
- ClientProxy (throws exception if at logical client, i.e. world.isRemote = false)

See #740.

### FrequencyRepository
Used to calculate timing for when a task should be done.
Is used by configurations: 1,2,3
Is available by:
- ServerProxy 
- ClientProxy 

### DurationRepository
Used to store and calculate the expiry of state.
Is used by configurations: 1,2,3
Is available by:
- ServerProxy 
- ClientProxy 

### ParticleRenderingRepository
Used to store particles to be rendered.
Is used by configurations: 1,2 (i.e. when FMLEnvironment.dist=CLIENT)
Is available by:
- ClientProxy 

Uses the duration repository as backend.

### CharmedMobsRepository
Two implementation of the repository:
* ServerSideCharmedMobsRepository 
* ClientSideCharmedMobsRepository

#### ServerSideCharmedMobsRepository
Used to to store state about charmed mobs
Is used by configurations: 2,3 (i.e. when world.isRemote = false)
Is available by:
- ServerProxy 
- ClientProxy (if world.isRemote = false)

#### ClientSideCharmedMobsRepository
Used to store a bit information about charmed mobs to support rendering.
Is used by configurations: 1,2 (i.e. when FMLEnvironment.dist=CLIENT)
Is available by:
- ClientProxy (if world.isRemote = true)

Both implementations uses the duration repository as backend.

### BlockDirectivesRepository
Used to process blocks.
Is used by configurations: 2,3 (i.e. when world.isRemote = false)
Is available by:
- ServerProxy 
- ClientProxy (throws exception if at logical client, i.e. world.isRemote = false)

### TemporaryBlockRepository
Used to process temporary blocks.
Is used by configurations: 2,3 (i.e. when world.isRemote = false)
Is available by:
- ServerProxy 
- ClientProxy (throws exception if at logical client, i.e. world.isRemote = false)

### MobCommanderRepository
Used to store commander state.
Is used by configurations: 2,3 (i.e. when world.isRemote = false)
Is available by:
- ServerProxy 
- ClientProxy (throws exception if at logical client, i.e. world.isRemote = false)

See #745 for current lack of rendering in commit fa08adb.

### TeamRepository
Used to store team members.
Is used by configurations: 2,3 (i.e. when world.isRemote = false)
Is available by:
- ServerProxy 
- ClientProxy (throws exception if at logical client, i.e. world.isRemote = false)

See #746 for current lack of rendering in commit dc158e9.


### TargetRepository
Used to store targeted entities .
Is used by configurations: 2,3 (i.e. when world.isRemote = false)
Is available by:
- ServerProxy 
- ClientProxy (throws exception if at logical client, i.e. world.isRemote = false)

See #747 for current lack of rendering in commit dc158e9.


