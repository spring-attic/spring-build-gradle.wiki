TODO

-  git clone --recursive $PROJECT_GIT_URL
-  GRADLE_OPTS="..." ./gradlew build
-  gradle eclipse | gradle idea
-  IDE import

## Clone and build
```bash
git clone git@git.springsource.org/spring-integration/spring-integration.git
cd spring-integration
GRADLE_OPTS="-XX:MaxPermSize=512m -Xmx1024m" ./gradlew build
```
process should result in:

     BUILD SUCCESSFUL


## Import into Eclipse
* `./gradlew eclipse`
* `Eclipse->File->Import->Existing projects into workspace->$PROJECT_ROOT`

## Or, import into IDEA
* `./gradlew idea`
* import into IDEA as usual
