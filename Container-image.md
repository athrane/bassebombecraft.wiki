
# Introduction
A container image is created with a Minecraft server and the server version of the mod. 

The image is built as part of the [build pipeline](https://github.com/athrane/bassebombecraft/wiki/Build#build-pipeline).

# Image details 

The image is created from a [Docker file](https://github.com/athrane/bassebombecraft/blob/master/Dockerfile).

The image is derived from the [itzg/minecraft-server](https://github.com/itzg/docker-minecraft-server) image. 

The Bassebombecraft mod is added to the `/data/mods` directory.

The Minecraft server logging is setup using a [Log4j configuration](https://github.com/athrane/bassebombecraft/blob/master/docker-log4j2.xml). 
All logs are stored in the `/data/logs directory`.
(TODO: verify the log4j configuration is working)

# Image publication 

The image is published to DockerHub by the name: [bassebombecraft/minecraft](https://hub.docker.com/r/bassebombecraft/minecraft).
