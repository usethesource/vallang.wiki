For deploying releases, please use the `mvn release:prepare` command of the [maven release plugin](https://maven.apache.org/maven-release/maven-release-plugin/). The plugin takes care of bumping the version numbers and tagging the release in the version control system. Using the release plugin facilitates the goal of *usethesource.io* to use semantic versioning.


## Example Releasing Version 0.5.2

During development of version 0.5.2 of the rascal-value library, its version number reads 0.5.2-SNAPSHOT. In the version control system there might be several commits that all relate to the running version 0.5.2-SNAPSHOT. Upon releasing a version, the maven release plugin takes that there is exactly one commit with the version string 0.5.2 (without the SNAPSHOT postfix). 

When executing `mvn release:prepare` you get three questions answered:
> What is the release version for "value"? (org.rascalmpl:value) 0.5.2: : 

> What is SCM release tag or label for "value"? (org.rascalmpl:value) value-0.5.2: : v0.5.2

> What is the new development version for "value"? (org.rascalmpl:value) 0.5.3-SNAPSHOT: : 

Due to our naming schema, we only change the proposed SCM release tag (i.e., from `value-0.5.2` to `v0.5.2`). The executed maven command takes care pushing the version tags and commits concerned (due to the version bumping) to the repository on github.


## Current Limitations / TODO's

### Investigating if we can preconfigure our naming schema for the SCM release tag

### Files to edit in depending projects, let's say Rascal:

While the Rascal project uses Tycho to depend on the value project and also has a nested jar inside, these files have to be updated manually:

* META-INF/MANIFEST.MF (update the version numbers)
* build.properties (update the version numbers)
* .classpath (update the version numbers)
* pom.xml (update the version numbers)
* lib/value-0.5.2.jar  (replace the old 0.5.1 file)
* lib/value-0.5.2-sources.jar (replace the old 0.5.1 file) 

### Jenkins build server skips building the canonical release commit

Problem: The maven release plugin performs several commits and pushes them in one go to github. When fetching the updates from github, the Jenkins build server however only performs a build for the last commit, skipping the commit designating the release.

Current workaround: Logging in on the build server and manually building the release such that it is available in the local maven repository of the build server. You first have to navigate to the source folder where the rascal-value is located on the disk. Below you find the commands for then building the release locally:

```
mvn checkout v0.5.2
mvn clean install
mvn checkout master
```

alternatively you can add a pre-cooked jar to the maven repo on the build server:
```
mvn install:install-file -DgroupId=org.rascalmpl -DartifactId=value -Dversion=0.5.2 -Dpackaging=jar -Dfile=/ufs/jurgenv/value-0.5.2.jar
```
