
## Set up release-specific properties

The release process for Spring projects requires uploading to Amazon S3, deploying Maven artifacts to maven.springframework.org, ssh access to static.springframework.org for documentation uploads, and in the case of GA releases synchronization with Maven Central via SourceForge SVN.  The Spring Gradle build is designed to perform each of these tasks automatically, but certain properties are required to do so.

It is recommended that these properties be written to `$HOME/.gradle/gradle.properties`. This file is automatically detected by Gradle, and all properties within are included as properties of the project being built.  Putting sensitive information such as usernames and passwords in this file is superior to putting them within your project''s dedicated gradle.properties file because doing so a) does not dirty the source tree, and b) runs no risk of being inadvertently checked in.

Here is an example `$HOME/.gradle/gradle.properties` file (S3 keys are bogus):

```bash
role=buildmaster
s3AccessKey=9FBW3F5KBA219ZBTLK96
s3SecretAccessKey=qbKaBCDEqALzx9FpdW8KT9MlqFG4MAkXbdkL8mNo
sshUsername=cbeams
sshPrivateKey=/Users/cbeams/.ssh/id_rsa
sshHost=static.springsource.org
remoteDocRoot=/var/www/domains/springframework.org/static/htdocs
mavenSyncRepoDir=/tmp/m2syncRepo/
```

<table>
    <thead>
        <th>Key</th>
        <th>Description</th>
    </thead>
    <tr>
        <td>role</td><td>setting to *buildmaster* indicates to the gradle build that certain tasks (such as uploadArchives) should be evaluated and made available</td>
    </tr>
    <tr>
        <td>s3[Secret]AccessKey</td><td>Used for uploading distribution zip to Amazon s3 'dist.springframework.org' buckect. Obtain these from a SpringSource administrator.</td>
    </tr>
    <tr>
        <td>sshUsername</td><td>TODO</td>
    </tr>
    <tr>
        <td>sshPrivateKey</td><td>TODO</td>
    </tr>
    <tr>
        <td>sshHost</td><td>TODO</td>
    </tr>
    <tr>
        <td>remoteDocRoot</td><td>TODO</td>
    </tr>
    <tr>
        <td>mavenSyncRepoDir</td><td>TODO</td>
    </tr>
</table>


## Build locally

```bash
git clone --recursive $PROJECT_GIT_URL
cd $PROJECT_DIR_NAME
GRADLE_OPTS="-Xmx1024m" ./gradlew build
```

Where $PROJECT_GIT_URL is something like `git@git.springsource.org:spring-integration/spring-integration.git`, and $PROJECT_DIR_NAME is `spring-integration`.  *The Git URL used should have write access in order to push version changes and tags.*

All tests should pass.


## Increment project version

Edit `gradle.properties` in the project root. and modify the `version` property as appropriate.
`git commit -m"Releasing version 2.0.0.RC2"`


### Inspect distribution zip contents

cd into the root project''s `build` directory and unzip the distribution zip:
```
```

### Inspect documentation zip contents

cd into `docs/build` directory and unzip the distribution zip:
```
```

## Publish

`./gradlew uploadArchives`
