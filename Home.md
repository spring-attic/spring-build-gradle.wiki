## What is the Spring Gradle build?

In concrete terms, the Spring Gradle build consists of a single Gradle `[[buildSrc|http://www.gradle.org/0.9-rc-3/docs/userguide/userguide_single.html#sec:build_sources]]` directory shared across Spring projects as a [[git submodule|git submodule essentials]].  Over time, the effort will expand to include a number of independently maintained and released Gradle plugins; for the moment, all shared sources are within this single project and git repository.

In more general terms, however, the project aims to provide comprehensive documentation for the infrastructure and practices involved in creating, maintaining and releasing Spring open source projects.  This is not always limited to Gradle-based builds.  For example, [[spring project versioning]] details the semantics of Spring project versions, which apply no matter the build system used.

Within this wiki you'll find quick start guides for developers operating the Gradle build, as well as for buildmasters creating new projects or migrating existing ones to Gradle; you'll learn how to find help, tips and tricks for using Gradle, and more.


## Detailed documentation

*Build operators* use the build everyday.  *Build masters* maintain it and deal with project releases.

### For build operators

* [[Getting started developing with a Spring Gradle project]]

### For build masters

* [[New project checklist]]
* [[Handling IDE metadata]]
* [[Migrating from Maven]]
* [[Creating a project from scratch]]
* [[How to support optional and provided dependencies]]
* [[OSGi support with Bundlor]]
* [[release process]]
    * [[verify artifacts before publication]]
    * [[verify artifacts after publication]]
    * [[spring project versioning]]
    * [[best practices for tagging]]


## FAQ

### Which projects currently use the Spring Gradle build?

See [[spring projects built with gradle]].

### Is there IDE tooling for the Gradle build?

### How do I install Gradle?  What version do I need?

Thanks to the Gradle Wrapper, You do not need to install Gradle.
instead, set up an alias.

### Can the build publish artifacts to the SpringSource EBR?

### Why did we choose to use Git submodules?

### How do I specify 'optional' or 'provided' dependencies?

### How can I keep up to date with this documentation?

* 'Watch' this repository via GitHub, and use your GitHub RSS feed
* Use the Fisheye RSS feed (TODO: link)

### How can I get help?

* Search for and file issues at https://issues.springsource.org/browse/GRADLE
* Search and post on the forum / mailing list (TODO: link)
