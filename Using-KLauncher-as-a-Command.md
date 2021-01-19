# Available arguments
* <GAME_JAR> (--game) This is the jar file for the actual game. Path must be relative to WORKING_DIR
* <ENGINE> (--engine) This is optional but this is the jar file for the engine. If not present will auto download from [ci.potatocorp.dev](https://ci.potatocorp.dev/view/Kakara/job/Engine/) Path must be relative to WORKING_DIR
* <WORKING_DIR> (--dir) this is a required. This is the active directory Java. 

### Example Shell Script
```shell
gradle clean shadowJar
./klauncher --game ../build/libs/client-1.0-SNAPSHOT-all.jar --working_dir client/test/⏎   
```