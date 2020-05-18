
# Shadowing of 3. party libraries

In order to support usage of the mod on a server, then mod uses the [Gradle Shadow plugin](https://imperceptiblethoughts.com/shadow/) 
to include these 3. party libraries within the generated jar file:
* Apache HTTP components / httpcore 
* Apache HTTP components / httpclient
* Apache Commons Logging 

See Issue #693 for additional information.

# CI

A build pipeline is implemented using GitHub Actions.

The pipeline consists of these steps:

* **Build of the mod jars**. Both a client and server version is built.
* 



For more info, the pipeline is implemented in the file:
[build.yml](https://github.com/athrane/bassebombecraft/blob/master/.github/workflows/build.yml)



