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
