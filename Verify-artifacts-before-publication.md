During the [[release process|Release your project]], it is a good idea to manually sanity-check build artifacts before publishing them live.  The following is a not necessarily complete checklist of verifications you may wish to do.  This is an especially good idea if it is your first release or there have been major changes in the build since the last.

## Inspect maven artifacts

### Install Maven artifacts locally

1. Wipe out your project's Maven artifacts within your .m2 cache, e.g.:
```bash
rm -rf ~/.m2/repository/org/springframework/integration
```
2. Run `gradle install` to generate and install Maven POMs and Jars into your local Maven cache at `$HOME/.m2/repository`

### Ensure optional / provided dependencies show up correctly in poms

Find one or more of your poms within `$HOME/.m2/repository`.  Inspect the `<dependencies/>` section to ensure that optional and provided dependencies show up as expected.

### Ensure dependency exclusions show up correctly in poms

As above, inspect the installed POM(s) `<dependencies/>` section to ensure that dependency exclusions are present as expected.

### Build a sample project that depends via Maven on the newly released version

Many projects already have Maven-based samples.  Simply update one of these to depend on the newly released version, and ensure that everything works as expected.


## Inspect distribution zip

### Expand archive
* `unzip -q ${PROJECT_ROOT}/build/${PROJECT_NAME}-${VERSION}.zip`
* `cd ${PROJECT_NAME}-${VERSION}`

### Open API docs and ensure project version is correct
* Open `docs/api/index.html`
* Docs should contain current project version; all links should resolve

### Open reference docs and ensure project version is correct
For each reference format (`pdf`, `html`, `htmlsingle`):

* Open and ensure content formatting, images, callouts, project versions are intact

### Verify 'info' docs are up to date, contain current project version, etc

* changelog.txt
* readme.txt
* license.txt

### Verify OSGi manifests if appropriate

If your project uses the Bundlor plugin to write OSGi manifests, take a moment to expand one or two of your jars and ensure metadata is present as expected:

* `cd ${DIST_ZIP_DIR}/bin`
* `unzip -q <jar-file>`
* `less META-INF/MANIFEST.MF`

The manifest should contain correct values for:

* Bundle-ManifestVersion
* Bundle-Name
* Bundle-SymbolicName
* Bundle-Vendor
* Bundle-Version
* Export-Package
* Import-Package
* Manifest-Version

----

Go back to [[release your project]]
