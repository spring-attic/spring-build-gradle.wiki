These instructions apply only to GA releases!  If you are publishing a milestone, RC or snapshot, please disregard and go back to [[release your project]].

Publishing to Maven Central happens via an rsync process between Sonatype and our old Subversion repository at https://springframework.svn.sourceforge.net/svnroot/springframework/repos/repo.  Please be aware that this synchronization process is typically very slow, taking as much as a full day to detect and publish the changes.  We will improve this in the future by publishing directly to oss.sonatype.org, but in the meantime...

These instructions will get you set up to publish your release/GA artifacts into that repository.  When complete, the spring-build-gradle sources will automatically recognize that you are releasing GA artifacts and will populate the local sync repo during the normal build.

There are three basic steps:

1. set up the sync repository locally (instructions immediately below)
2. run your gradle build [[release your project]] as usual
3. svn commit the release artifacts to the sync repository (instructions also below)

_Note that the local path '/tmp/maven-sync-repo' is used consistently below for instructional purposes, but you may use any path you wish._


Detailed steps:

* Ensure you have write access to write to the repository.  This is based on your user/pass at source forge.  Ask your friendly sysadmin@ to give you access if need be.
* Check out the repository (this will take a while as it contains a huge number of jars)

```
svn co https://springframework.svn.sourceforge.net/svnroot/springframework/repos/repo /tmp/maven-sync-repo
```

* edit ~/.gradle/gradle.properties and add

```
mavenSyncRepoDir=/tmp/maven-sync-repo
```

* run the gradle build as per instructions in [[release your project]]
* cd /tmp/maven-sync-repo
* commit all new artifacts to sync repo

```
svn stat | grep ? | cut -b8- | xargs svn add
svn stat # ensure everything looks as it should
svn commit -m"Spring Integration 2.1.0.RELEASE"
```

* Wait patiently.  As mentioned above, it can take as long as 24 hours for the rsync process to detect the changes and complete the transfer.

---

Go back to [[release your project]]