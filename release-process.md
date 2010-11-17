
This release process applies to all git-based projects built using the Spring Gradle build.  For clarity the steps below use Spring Integration git URLs, versions, directories, etc.  Replace these values as appropriate.


## Quick summary of steps

1. ensure `$HOME/.gradle/gradle.properties` contains required entries as described below
1. `git clone --recursive git@git.springsource.org:spring-integration/spring-integration.git && cd spring-integration`
1. edit `gradle.properties` and change `springIntegrationVersion` to the release version, e.g. `2.0.0.RC2`
1. `GRADLE_OPTS='-XX:MaxPermSize=1024m -Xmx1024m' ./gradlew build` and [[verify artifacts before publication]]
1. `git commit -am'Release version 2.0.0.RC2'`
1. `git tag v2.0.0.RC2` based on [[best practices for tagging]]
1. `./gradlew uploadArchives` and [[verify artifacts after publication]]
1. Edit `gradle.properties` and change `springIntegrationVersion` to the next development version, e.g. `2.0.0.BUILD-SNAPSHOT`
1. `git commit -am'Update version to 2.0.0.BUILD-SNAPSHOT'`
1. `git push && git push --tags`
1. (GA releases only) `cd $MAVEN_SYNC_REPO && svn commit -m"Spring Integration 2.0.0.RC2"`


## What you will need

* A reasonably fast internet connection in order to publish artifacts
* git 1.7.2 or better in order to clone, commit, tag and push version changes
* git write access to the project being released in order to push version changes and tags
* Access keys to dist.springframework.org and maven.springframework.org S3 buckets in order to publish dist zip and Maven artifacts
* Key-based SSH authentication to static.springframework.org in order to publish docs
* Membership in the 'springorg' group on static.springframework.org in order to have write access to docs directories
* (GA releases only) Subversion 1.6.5 or better
* (GA releases only) Local checkout of and write access to https://springframework.svn.sourceforge.net/svnroot/springframework/repos/repo
* `$HOME/.gradle/gradle.properties` containing entries described below. *Change values as appropriate.*
```bash
role=buildmaster
s3AccessKey=<access-key>
s3SecretAccessKey=<secret-key>
sshUsername=cbeams
sshPrivateKey=/Users/cbeams/.ssh/id_rsa
sshHost=static.springsource.org
remoteDocRoot=/var/www/domains/springframework.org/static/htdocs
mavenSyncRepoDir=/Users/cbeams/Work/spring-build/sourceforge-sync-repo
```

Contact sysadmin@springsource.com for all permissions or access-related issues.
