1. Clone project to folder
2. Open project using "AndroidStudio"
3. If console will display error `Error:No such property: GROUP for class: org.gradle.api.publication.maven.internal.ant.DefaultGroovyMavenDeployer` go to `jobmanagerlib` folder open `build.gradle` and comment the line `apply from: 'https://raw.github.com/andrejlukasevic/gradle-mvn-push/master/gradle-mvn-push.gradle'`
This line needed for uploading artifacts to artifactory repository. As there is no property files it fails to synchronize. If you dont want to upload artifacts, then just leave step 3  
If you want to upload files to artifactory.  
Add these files:  
In root project folder create or add to `gradle.properties`  

```
NEXUS_USERNAME=myusername
NEXUS_PASSWORD=mypassword

signing.keyId=84as4d
signing.password=5324111asd
signing.secretKeyRingFile=key.gpg

VERSION_NAME=1.0.0-SNAPSHOT
VERSION_CODE=1
GROUP=com.github.mygitaccount

POM_DESCRIPTION=Android Job Manager
POM_URL=https://github.com/mygitaccount/android-priority-jobqueue
POM_SCM_URL=https://github.com/mygitaccount/android-priority-jobqueue
POM_SCM_CONNECTION=scm:git@github.com:mygitaccount/android-priority-jobqueue.git
POM_SCM_DEV_CONNECTION=scm:git@github.com:mygitaccount/android-priority-jobqueue.git
POM_LICENCE_NAME=MIT License
POM_LICENCE_URL=http://www.opensource.org/licenses/mit-license.php
POM_LICENCE_DIST=repo
POM_DEVELOPER_ID=yourid_canbename
POM_DEVELOPER_NAME=Andrej Lukasevic
```

Add generated `gpg` key to the root folder  
`gpg` key can be generated using [gpg4win](http://www.gpg4win.org/) software  

After generating key, publish it on keys servers.

Add gradle.properties file to the jobmanagerlib model folder with content:

```
POM_NAME=Job Queue Library
POM_ARTIFACT_ID=job-queue-manager
POM_PACKAGING=aar
```

To upload Artifacts to Artifactory run Gradle task "uploadArchives". You can do that by using AndroidStudio, just open Gradle meniu (Gradle logo on the right side of the IDE screen) and run the task bi clicking on it