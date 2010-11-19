TODO


- [ ] Tailoring the build to your project needs
    - [ ] Gradle Javadoc: http://gradle.org/0.9-rc-3/docs/javadoc/
    - [ ] Gradle User Guide:
          http://www.gradle.org/0.9-rc-3/docs/userguide/userguide_single
          .html


- [ ] Common build script customizations (make this its own FAQ?)
    - [ ] How do I override the default name for Jar artifacts?
              Per
              http://gradle.org/0.9-rc-3/docs/javadoc/org/gradle/api/tas
              ks/bundling/Zip.html:
              
              jar {
    archiveName = "insight-${project.name}"
}
