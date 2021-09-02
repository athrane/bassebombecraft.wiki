Notes on how to setup different debugging configurations to reproduce issues.

# MMC client and Eclipse server
1. Create client instance in MMC and add mod with correct version
2. Delete directory `bassebombecraft/run` in project
3. Start server (using `runServer` configuration)
4. Open `bassebombecraft/run/eula.txt` and set `eula=true`
5. Open `bassebombecraft/run/server.properties` and set `force-gamemode=true`
6. Open `bassebombecraft/run/server.properties` and set `gamemode=creative`
7. Start server (using `runServer` configuration)
8. Log on using MMC client