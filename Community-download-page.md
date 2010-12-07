The [[Spring Community Download|http://www.springsource.com/products/spring-community-download]] page is an application that reads metadata from objects in the `[[dist.springframework.org|shrub.appspot.com/dist.springframework.org/]]` S3 bucket.

It determines which of those objects are distribution zips and expects the following S3 metadata to be present in order for an item to show up in the list of downloads:

* `project.name`, e.g., spring-integration
* `release.type`, one of { milestone, release, snapshot }
* `bundle.version`, e.g., 2.0.0.BUILD-SNAPSHOT, 2.0.0.M1, 2.0.0.RC1, 2.0.0.RELEASE
* `package.file.name`, e.g., spring-integration-2.0.0.RELEASE.zip

The download page application runs every half-hour, so newly uploaded zips may take some time to appear.