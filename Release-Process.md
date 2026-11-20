* Any [*core-dev*](https://github.com/orgs/oss-review-toolkit/teams/core-devs) can technically do releases. The only requirement is to be able to push tags. Mostly, @sschuberth does the releases, so he's a good contact in case of questions.
* Once a week, before the [ORT Community Meeting](https://github.com/oss-review-toolkit/ort/wiki/ORT-Community-Meeting), the *core-dev* follows these steps to do a relase from a local working tree:
  1. Check out the `main` branch: `git checkout main`
  2. Ensure local `main` is in sync its remote tracking branch: `git pull --ff-only`
  3. Calculate the version and create the local `<tag>` for the release: `./gradlew releaseVersion --check-remote`
  4. Push the newly created local tag to the remote (usually `origin`): `git push origin <tag>`
  5. Wait for the [release workflow](https://github.com/oss-review-toolkit/ort/actions/workflows/release.yml) to get triggered and artifacts to get published on [Maven Central](https://mvnrepository.com/artifact/org.ossreviewtoolkit).
* Renovate should then soon propose update PRs to the various ORT-related projects.