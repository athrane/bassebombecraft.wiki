
A custom sound is a a sound defined by the mod.

# Definition of custom sounds
Custom sounds are defined in the configuration file `src/main/resources/assets/bassebombecraft/sounds.json`.

An example of a custom sound definitions:
```
  "resize_target": {
    "category" : "player",
    "sounds": [{
        "name": "bassebombecraft:resize",
        "stream": false
      }
    ]
  },

  "default_sound": {
    "category" : "player",
    "sounds": [{
        "name": "bassebombecraft:shootwhoosh",
        "stream": false
      }
    ]
  }
```

The ID of the sound (e.g. `resize_target`) must match the name is to register the sound within the code, e.g. in the `RegisteredSounds` class.

The name (e.g. `resize`) must match the file name in the sound asset folder, e.g. `resize.ogg`.

Use `stream == false`. As stream == true is for long sound effects and Minecraft only supports 8 streams concurrently. In order to use `stream == false` keep the sound effects short, e.g. max 3 seconds long.

# Placement of sound assets 
Sound asset files (.ogg) are placed in `src/main/resources/assets/bassebombecraft/sounds`.

# Registration of custom sounds
See the [Registration page](https://github.com/athrane/bassebombecraft/wiki/Design:-Registration) for info about registration of custom sounds. Custom sounds are defined in the class `RegisteredSounds` where the sounds are registered using a deferred register.

Examples of some registered sounds:
```
public class RegisteredSounds {
	public static final DeferredRegister<SoundEvent> SOUNDS_REGISTRY = create(SOUND_EVENTS, MODID);

	public static final RegistryObject<SoundEvent> DEFAULT_SOUND = register("default_sound");
	public static final RegistryObject<SoundEvent> SHOOT_SKULL_PROJECTILE_SOUND = register("shoot_skull_projectile");
	public static final RegistryObject<SoundEvent> RESIZE_TARGET_SOUND = register("resize_target");

	static RegistryObject<SoundEvent> register(String key) {
		ResourceLocation location = new ResourceLocation(MODID, key);
		SoundEvent soundEvent = new SoundEvent(location);
		Supplier<SoundEvent> splSound = () -> soundEvent;
		return SOUNDS_REGISTRY.register(key, splSound);
	}
}
```
## The default sound
The default sound registered with the ID `default_sound` is used by the configuration classes if no other sound is defined.

The class `ItemConfig` for configuration of items (e.g. books) will set it as the default sound if the no-sound factory method is used.

The class `InventoryItemConfig` for configuration of items (e.g. books) will set it as the default sound if a no-sound factory method is used.

**Please notice: Even if a default is configured the item must implement logic to play the sound.**

# Using operators to play sounds 
The operator 
[PlaySound2](https://github.com/athrane/bassebombecraft/wiki/Design:-Operator-framework#playsound2) 
supports play back of a custom sound.