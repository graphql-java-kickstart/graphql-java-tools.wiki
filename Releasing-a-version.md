## Steps to release a new version
1. (Optionally) set the release version in the pom file, it should end with `SNAPSHOT`
1. Update the version in the documentation files
1. Go to Travis and select `More options > Trigger build` on `master`
1. Add the following environment variable to the **Custom Config** screen
    ```
    env:
      - RELEASE=true
    ```
1. Create a [new release on GitHub from the tag Maven just created](https://github.com/graphql-java-kickstart/graphql-java-tools/releases)
1. Sync the release [from Bintray to Maven Central](https://bintray.com/graphql-java-kickstart/releases/graphql-java-tools#central)
1. The above should cause the release to be synced to [Maven Central automatically](https://repo1.maven.org/maven2/com/graphql-java-kickstart/graphql-java-tools/)
