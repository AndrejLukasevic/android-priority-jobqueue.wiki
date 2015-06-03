1. Clone project to folder
2. Open project using "AndroidStudio"
3. if console will display error `Error:No such property: GROUP for class: org.gradle.api.publication.maven.internal.ant.DefaultGroovyMavenDeployer` go to `jobmanagerlib` folder open `build.gradle` and comment the line `apply from: 'https://raw.github.com/andrejlukasevic/gradle-mvn-push/master/gradle-mvn-push.gradle'`
This line needed for uploading artifacts to artifactory repository. As there is no property files it fails to synchronize.
If you want to upload file to artifactory. Add these files:
In root project folder create or add to `gradle.properties`

	POM_DEVELOPER_NAME=Andrej Lukasevic



