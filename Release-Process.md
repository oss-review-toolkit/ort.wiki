* Any [*core-dev*](https://github.com/orgs/oss-review-toolkit/teams/core-devs) can technically do releases. So far, only @sschuberth has done releases, so ask him in case of questions.
* Once a week, before the [ORT Community Meeting](https://github.com/oss-review-toolkit/ort/wiki/ORT-Community-Meeting), the *core-dev* checks out the latest `main` and runs these commands locally:
  * `./gradlew releaseVersion` (to create a local release tag in Git)
  * `git push origin <tag>` (to push the created `<tag>` and trigger the release workflow on GitHub)
* Then remotely:
  * Wait for the [release workflow](https://github.com/oss-review-toolkit/ort/actions/workflows/release.yml) to succeed.
  * Inspect the [releases page](https://github.com/oss-review-toolkit/ort/releases) for proper notes / artifacts being published.
  * Login at [OSSRH](https://oss.sonatype.org/) and:
    * Go to the *Staging Repositories* (select on the left-hand side under *Build Promotion*).
    * If no staging repository is shown, click on *Refresh* in the top bar.
    * Click on the staging repository, and use *Content* tab in the bottom area to inspect the artifacts for completeness and consistency.
    * From the top bar, *Close* the staging repository.
    * Wait for the *Release* button to not be grayed out (eventually click on *Refresh* again).
  * Wait for artifacts to get [published on Maven Central](https://mvnrepository.com/artifact/org.ossreviewtoolkit).