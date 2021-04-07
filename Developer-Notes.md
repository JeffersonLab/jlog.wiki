# How to publish a new release to Maven Central

In order to execute the Gradle _publishMavenPublicationToOSSRHRepository_ task you need to have credentials set (usually in _~/.gradle/gradle.properties_ file).  The following properties are needed:

* ossrh.user
* ossrh.token
* signing.keyId
* signing.password
* signing.secretKeyRingFile

# Update Javadocs

Make sure to update the gh-pages branch in the repo with the latest Javadocs.  If you want to get fancy, create new directory for each version so history of API docs is maintained and an index.html can be used to select version.