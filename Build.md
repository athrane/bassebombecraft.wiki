
# Shadowing of 3. party libraries

In order to support usage of the mod on a server, then mod uses the [Gradle Shadow plugin](https://imperceptiblethoughts.com/shadow/) 
to include these 3. party libraries within the generated jar file:
* Apache HTTP components / httpcore 
* Apache HTTP components / httpclient
* Apache Commons Logging 

See Issue #693 for additional information.

# Build pipeline

A build pipeline is implemented using GitHub Actions.
The pipeline consists of these steps:

* **Build of the mod jars**. Both a client and server version is built.
* **Creation of a Minecraft server container**. A Docker image is created with a Minecraft server and the server version of the mod. The image is derived from the [itzg/minecraft-server](https://github.com/itzg/docker-minecraft-server) container. The image is published to DockerHub by the name: [bassebombecraft/minecraft](https://hub.docker.com/r/bassebombecraft/minecraft).
* **Test of the mod**. The container is started and mod is subjected to tests. Currently the only implicit test is that the container can start up without class loading errors.
* **Creation of a release**. A draft GitHub release is created with both the client and server version of the mod.
* **Static code analysis**. SonarCube is used to do an analysis of the source code. The result is published to [SonarCloud](https://sonarcloud.io/dashboard?id=athrane_bassebombecraft).


For more info, the pipeline is implemented in the file:
[build.yml](https://github.com/athrane/bassebombecraft/blob/master/.github/workflows/build.yml)



