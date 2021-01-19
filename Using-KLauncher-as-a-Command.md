# Available arguments
* <GAME_JAR> (--game) This is the jar file for the actual game. 
* <ENGINE> (--engine) This is optional but this is the jar file for the engine. If not present will auto download from [ci.potatocorp.dev](https://ci.potatocorp.dev/view/Kakara/job/Engine/)
* <WORKING_DIR> (--dir) this is a required. This is the active directory Java. 

### Example Shell Script
```shell
gradle clean shadowJar
./klauncher --game client/build/libs/client-1.0-SNAPSHOT-all.jar --working_dir client/test/⏎   
```