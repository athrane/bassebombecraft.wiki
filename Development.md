
# Repo branches
The repository has several branches:
- A development branch for each releases:
[dev-1.31](https://github.com/athrane/bassebombecraft/tree/dev-1.31),
[dev-1.32](https://github.com/athrane/bassebombecraft/tree/dev-1.32), etc.
- Master branch: [master](https://github.com/athrane/bassebombecraft/tree/master)

# JVM settings

## Debugging classloading

In order to debug the class loading, add these JVM arguments:
`-XX:+UnlockDiagnosticVMOptions -verbose:class -XX:LogFile=./jvm.log` 