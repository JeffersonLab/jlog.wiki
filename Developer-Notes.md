# How to publish a new release to Maven Central

In order to execute the Gradle _publishMavenPublicationToOSSRHRepository_ task you need to have credentials set (usually in _~/.gradle/gradle.properties_ file).  The following properties are needed:

* ossrh.user
* ossrh.token
* signing.keyId
* signing.password
* signing.secretKeyRingFile