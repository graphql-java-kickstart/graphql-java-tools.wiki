## Steps to release a new version
1. (Optionally) set the release version in the pom file, it should end with `SNAPSHOT`
1. Update the version in the documentation files
1. Go to `Actions > Release > Run Workflow` and run the workflow on `master`
    1. This should publish the release to [Maven Central automatically](https://central.sonatype.com/artifact/io.github.graphql-java-kickstart/graphql-java-tools/versions)
    1. And open a new PR with a version bump changes
1. Review and merge the PR that was created by the workflow
1. Create a [new release on GitHub from the tag that was just created](https://github.com/graphql-java-kickstart/graphql-java-tools/releases)

