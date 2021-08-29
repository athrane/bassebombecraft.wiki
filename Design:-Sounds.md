
# Definition of custom sounds
Custom sounds are defined in the configuration file `src/main/resources/assets/bassebombecraft/sounds.json`.

An example of a custom sound:

`  "resize_target": {`
    `"category" : "player",`
    `"sounds": [{`
        `"name": "bassebombecraft:resize",`
        `"stream": false`
      `}`
    `]`
  `},`

The name (e.g. `resize`) must match the file name in the sound asset folder, e.g. `resize.ogg`.

# Placement of sound assets 
Sound asset files (.ogg) are placed in `src/main/resources/assets/bassebombecraft/sounds`.


## Using operators to play sounds 
The operator 
[PlaySound2](https://github.com/athrane/bassebombecraft/wiki/Design:-Operator-framework#playsound2) 
supports play back of a custom sound.