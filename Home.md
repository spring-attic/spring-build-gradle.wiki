## What is the Spring Gradle build?

In concrete terms, the Spring Gradle build consists of a single Gradle `[[buildSrc|http://www.gradle.org/0.9-rc-3/docs/userguide/userguide_single.html#sec:build_sources]]` directory shared across Spring projects as a [[git submodule|git submodule essentials]].  Over time, the effort will expand to include a number of independently maintained and released Gradle plugins; for the moment, all shared sources are within this single project and git repository.

In more general terms, the project aims to provide comprehensive documentation for the infrastructure and practices involved in creating, maintaining and releasing Spring open source projects.  This is not always limited to Gradle-based builds.  For example, [[spring project versioning]] details the semantics of Spring project versions, which apply no matter the build system used.

Within this wiki you'll find quick start guides for developers operating the Gradle build, as well as for buildmasters creating new projects or migrating existing ones to Gradle; you'll learn how to find help, tips and tricks for using Gradle, and more.

Please note that the Spring Gradle build is not a general-purpose build for projects that *make use of Spring*.  It is a common set of build sources for open-source [[Spring projects built with gradle]].

## How to get answers and help

* Read the pages relevant to you in 'detailed documentation'
* Read the [[FAQ]]
* Search this wiki for relevant terms
* Browse the [[list of all wiki pages|https://github.com/SpringSource/spring-build-gradle/wiki/_pages]]
* Search the [[build issue tracker||http://issues.springsource.org/browse/GRADLE]]
* Ask questions on the forum/mailing list *TODO: which? provide link*
* File an issue if your question isn't answered

## Detailed documentation

*Build operators* are users of the build.  *Build masters* maintain it and deal with project releases.

### For build operators

* [[Get started]]
* [[Use Gradle effectively]]
* [[Use Git effectively]]

### For build masters

* [[Create your project]]
* [[Migrate your project from Maven to Gradle]]
* [[Keep your project build sources up to date]]
* [[Release your project]]


