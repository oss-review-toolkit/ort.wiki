This page hosts the agenda of deeply technical topics to be discussed by the core developers in a smaller round than the [Community Meeting](https://github.com/oss-review-toolkit/ort/wiki/Community-Meeting). If you want to contribute and have concrete technical questions, please ping us on [Slack](http://slack.oss-review-toolkit.org) to get invited to the meeting.

### Meeting Minutes

#### Future

- [Separate applying curations from analysis](https://github.com/oss-review-toolkit/ort/issues/6188) / apply curations for all package managers after all analyses finished
- Avoid the need to individually [filter out blank licenses](https://github.com/oss-review-toolkit/ort/pull/5996) or [blank authors](https://github.com/oss-review-toolkit/ort/pull/6039) by implementing this as post-processing for all package managers.
- Code style: Discuss nesting function inside functions. I hope we may end-up with a rule when it's ok / not ok to do.
- Should we support different configurations for the same scanner or different matchers for different storages? (https://github.com/oss-review-toolkit/ort/pull/7673#discussion_r1354338264)
- Proposed enhance of Contribution rules: Clearly separate upstream data models and its parsing from any other logic, such as the mapping to    
  ORT's model. Disallow the mixing to reduce maintenance cost.
- The combined use of JGit and the Git CLI is complicated to debug, especially when it comes to authentication. How can we simplify this?
- Simplify analyzer data model by removing issues from `PackageReference`, `DependencyReference`, `DependencyNode`, `DependencyGraphNode`.

#### 2026-12-08

- Remove ORT's built-in license resources in favor of (more) license fact providers.
  - Context: https://github.com/oss-review-toolkit/ort/issues/12559

#### 2026-12-01

- Revisit the FossID integration in ORT: https://github.com/oss-review-toolkit/ort/issues/12792

#### 2026-11-24

- License choices for "or-later" licenses
  - Expected effect on licenses, declared, detected, concluded, effective in
    SBOMs, NOTICE, other reports
  - Considering also: Text insertion from LICENSE files

#### 2026-11-10

- License choices for "or-later" licenses
  - https://github.com/oss-review-toolkit/ort/issues/12590
  - Discuss the two proposed implementations and decide for one:
    - https://github.com/oss-review-toolkit/ort/pull/12737
    - https://github.com/oss-review-toolkit/ort/pull/12699
  - Decision:
    - Selected approach 
      - Making OR and or-later choices in one go seems nice, but
        - cost (performance, complexity, maintainability, risk) is high.
        - for user, making choices separately is likely the more common case anywaay.
      - @fviernau will address AI review comments next, human review later.
- Single-line [KDoc Detekt rule](https://github.com/eclipse-apoapsis/ort-server/pull/6480#discussion_r4512242760)?
  - Yes, @mnonnenmacher will make a PR.
- Applying conflicting license finding curations: https://github.com/oss-review-toolkit/ort/issues/12746
  - Decision:
    - For each license finding, only the first matching license finding curation gets applied.
    - Ordering should be such that ort.yml entries take preceedence.
- Enable PR requirement to resolve all comments?
  - No, to be able to keep basically resolved discussions expanded for visibility.

#### 2026-10-20

1. LicenseChoices for `or-later / +`: https://github.com/oss-review-toolkit/ort/issues/12590
   - Discussion:
     - Real world use case
       - In simple license mapping: `EPL-1.0 -> EPL-1.0+`
       - license choice for EPL-1.0+ to be EPL-2.0
       - In notice file, mention the made choice for tracability.
     - `+` operator seems to be ok to use with any license, deprecations only targeted GNU license family
     - Enhancing SpdxExpression.validChoices() may lead to exploding size of the result / performance issues
       - Application of the or-later choices might be separated logically to allow for optimizations
     - License id version successor realtionship would be hardcoded for non-deprecated SpdxLicense enum entries 
     - No objections in general against this feature.
2. SnippetScanning use case: Excluding files for snippet scanner only
   - Real world use case:
     - Open source libraries included as source code
     - Using path excludes would not make sense WRT to excludes semantics
   - Is it reasonable / acceptable to have a mechanism to define excludes only for snippet scanners
   - Discussion
     - Adding a 2nd type of path excludes (only for snippet scanners) to ort.yml adds complexity to configuration,
       tendency to not do this, unless there really is no other feasible way.
     - For ScanOSS there is a new purl exclusion mechanism. It could be considered, but can be configured only via config.yml.
     - ScanOSS has a not yet exposed way to configure excluded paths. Making this configurable via a plugin option could be considered,
       but that can be used again only from config.yml.
     - Pointed out that the more general problem / solution would be to have a mechanism to tell ORT that
       a given directory is not part of the project sources but actually is a package and should be represented as
       such in the analyzer result.
       - This would also solve other problems, e.g. policy for dependencies would apply, it would be listed 
         as a dependency in the notice file and so forth.
3. Implement SnippetFinding-based use cases: https://github.com/oss-review-toolkit/ort/issues/12627
   - In general, representing a SnippetFinding only as License and CopyrightFinding seems to be at least a design smell,
     and is worth reconsidering, at least on a case-by-case / component way. 

#### 2026-10-13

- Case sensitivity in ORT identifier matchers
  - https://github.com/oss-review-toolkit/ort/issues/12591

#### 2026-09-22

- Filtering of "self-references" for snippet scanners.
- Configuring declared license mappings
  - https://github.com/oss-review-toolkit/ort/issues/11459
  - Some related old PRs: https://github.com/oss-review-toolkit/ort/pull/3347, https://github.com/oss-review-toolkit/ort/pull/8139, https://github.com/oss-review-toolkit/ort/pull/10334
- Evaluator plugins that produce violations in arbitrary ways.
- Support strings with 3 dots with version range matching.

#### 2026-09-08

- Finalize the [AI policy draft](https://github.com/oss-review-toolkit/ort/pull/12343).

#### 2026-09-01

- Discuss the [AI policy draft](https://github.com/oss-review-toolkit/ort/pull/12343).
- New Feature to exclude packages by ID: https://github.com/oss-review-toolkit/ort/issues/3537

#### 2026-06-30

- [Continue](https://github.com/oss-review-toolkit/ort-governance/issues/48) discussion about AI policy
- Discussion about the minimal possible options for the ORT Project File Package Manager
  - https://github.com/oss-review-toolkit/ort/pull/11958
  - https://github.com/oss-review-toolkit/ort-governance/blob/main/minutes/2025-12-02.md#agenda
  - https://github.com/oss-review-toolkit/ort/issues/10182#issuecomment-3570016746
- [package individualized license texts](https://github.com/oss-review-toolkit/ort/issues/11668)
  - [configuring license fact providers](https://github.com/oss-review-toolkit/ort/pull/12069)
  - Agree on on open questions / how to move forward

#### 2026-06-23

- [Continue](https://github.com/oss-review-toolkit/ort/wiki/Core-Developer-Meeting#2026-04-28) discussion about AI policy
- License Fact Provider refactorings
  - https://github.com/oss-review-toolkit/ort/pull/12034
  - https://github.com/oss-review-toolkit/ort/pull/11993

#### 2026-06-09

- [Continue](https://github.com/oss-review-toolkit/ort/wiki/Core-Developer-Meeting#2026-04-28) discussion about AI policy (skipped)

#### 2026-05-26

- File archive creation fixes: https://github.com/oss-review-toolkit/ort/pull/11870
  - We decided that all patterns (default and user-defined) will be prefixed with "**/" to ensure that files are archived recursively. This makes the creation of file archives consistent with other places using the license file patterns.

#### 2026-05-19

- [Continue](https://github.com/oss-review-toolkit/ort/wiki/Core-Developer-Meeting#2026-04-28) discussion about AI policy (skipped)

#### 2026-05-12

- Discuss enhancing shared reporter test input slow down development, see https://github.com/oss-review-toolkit/ort/pull/11792.
  e.g. SBOM reporters seem to be more important than other ones, but shared assets requires to update them all.
  - discussion results:
    - A good middle ground to using isolated assets for each reporter vs. using a single shared asset for 
      all reporters would be to have assets for different types.
    - For SBOM reporters, move towards an asset which is shared by SPDX and CycloneDX (only)
    - An alternative for future other cases can also be, to use an isolated asset during development iterations,
      and re-align once at the end of all iteration, to avoid the need for multiple updates to all expected result file of all reporters.
- Can we drop support for some old CycloneDX schema versions?
  - agreement: Simply keep the support as long as we get it for free. In case old versions start causing effort for ORT
               development, we will revisit the question.
- Discuss proposing an enhancements for "Acknowledgement" in CycloneDX, see 
  https://cyclonedx.org/docs/1.7/json/#metadata_tools_oneOf_i0_components_items_licenses_items_oneOf_i1_acknowledgement.
  - Frank will create an proposal as issue and share it in CycloneDX slack.

#### 2026-04-28

- SPDX Reporter: Support linkage information, https://github.com/oss-review-toolkit/ort/issues/11753
- Support overwriting license texts in context of a package: https://github.com/oss-review-toolkit/ort/issues/11668
- Define rules for AI usage in ORT repositories.
  - ORT Governance issue: https://github.com/oss-review-toolkit/ort-governance/issues/48

#### 2026-03-31

- [Remove the defects model](https://github.com/oss-review-toolkit/ort/pull/11633).
- [Make the `ort-project` artifact hash optional](https://github.com/oss-review-toolkit/ort/pull/11611).
- Discuss rules about what "breaking changes" should be (that result in a major version bump). A goal is to reduce major version bumps if realistically end-users are not affected by a change.
  - [Here](https://github.com/oss-review-toolkit/ort/wiki/Breaking-Change-Policy) is a start.

#### 2026-02-24

- Details about https://github.com/oss-review-toolkit/ort/issues/11484.

#### 2026-02-03

*skipped*

#### 2026-01-27

- Discuss https://github.com/oss-review-toolkit/ort/pull/11275 (@tsteenbe)
- Discuss direction ort-config example of production ready + https://github.com/oss-review-toolkit/ort-config/pull/383 (@tsteenbe)

#### 2025-12-09

- Discuss: Consuming dependency SBOMs and Adding dependencies to dependencies (https://github.com/oss-review-toolkit/ort/issues/11165)

#### 2025-11-25

- Please review https://github.com/oss-review-toolkit/ort/pull/11129.
  - Note that this is deliberately implemented for NPM only currently.
- Should we prefer

```kotlin
val condition = longConditionA &&
    longConditionB
```

or

```kotlin
val condition = longConditionA
    && longConditionB
```

i.e. putting the operator at the end of the previous line, or the beginning of the next line?
  - Do not enforce either way unless we can also auto-format.

#### 2025-11-18

- Is there a need to [replace URLs already in the analyzer](https://github.com/oss-review-toolkit/ort/issues/6698#issuecomment-1534331917)?
  - Taken to [ORT community meeting](https://github.com/oss-review-toolkit/ort/wiki/ORT-Weekly-Meeting#2025-11-20).

#### 2025-10-07

- FYI: https://github.com/oss-review-toolkit/ort/pull/10947
- Add an analyzer based on the package-list.yml format from the helper CLI.
  - Example file: https://github.com/oss-review-toolkit/ort/blob/main/cli-helper/src/funTest/resources/package-list.yml
  - Related issue: https://github.com/oss-review-toolkit/ort/issues/10182
  - There is a need for a simpler input format than SPDX when none of the package manager implementations can be used.
  - Design discussion:
    - Check which project and package metadata properties are missing.
    - Keep the flat list of dependencies for now.
    - Find a better name for the definition file, `package-list.yml` is too generic, an ORT specific name would be better.
    - Prefer using purls over ORT IDs (maybe only support purls).
    - The format currently has properties like `isExcluded` or `concludedLicense` which are usually set by curations. This raises the question if those properties should be kept, and if curations should be applied to the results of this package manager. The tendency in the discussion was to keep the properties and not apply curations, as the data is written by hand anyway and can be fixed in place.
  - Future improvement idea:
    - Automatically fetch metadata from https://deps.dev:
      - The user only has to provide an identifier/purl and then metadata for the package is automatically fetched from the service.
      - The user can disable this behavior (globally or per package, if required).
      - Metadata provided by the user is prioritized over metadata from the service.
      - A good choice to implement the deps.dev client might be: https://github.com/hfhbd/kfx
  - Bosch will start working on that, next steps are: Create a design document plus example files for review.


#### 2025-09-23

- Should usernames be secrets?
  - https://github.com/oss-review-toolkit/ort/pull/10866 changed the username for OSS Index to not be a secret anymore.
  - Usernames all still secrets in other plugins:
    - https://oss-review-toolkit.org/ort/docs/plugins/package-curation-providers/SW360
    - https://oss-review-toolkit.org/ort/docs/plugins/reporters/FossID
    - https://oss-review-toolkit.org/ort/docs/plugins/scanners/FossID
  - For consistency, we should make a general decision if usernames should be treated as secrets or not.

#### 2025-09-16

- Proposal to simplify our formatting rules to be able to:
  - Configure and share IntelliJ formatting configurations
  - Enable the usage of (fast!) CLI formatters to automatically format the code, i.e. using `detekt --auto-correct` without any static code analysis --> `ktlint`?
  - Configure the `.editorconfig` so other editors can also be used without formatting configuration.
    - ➡️ @MarcelBochtler will investigate further and propose solutions.
  - Get rid of the custom `detekt-rules`.

#### 2025-09-09

- Introduce a `Tag` for funTests that require external tools?
  - `RequiresExternalTool(Tag)`
  - (Unit) tests (non-funTests) should never require this tag.
- What more `LicenseFactProvider`s to add?
  - https://scancode-licensedb.aboutcode.org/ (online, with local caching)
  - Also look at https://github.com/oss-review-toolkit/ort/issues/2625 again.
- How to proceed with
  - [Gradle variant tracking PR](https://github.com/oss-review-toolkit/ort/pull/9817)
    - As a first step, only track variants in the ORT model for Gradle dependencies.
  - [Fixing the license archiver for source artifacts](https://github.com/oss-review-toolkit/ort/pull/10772)
    - Probably start with a minimal solution for `ArtifactProvenance` and Maven `META-INF` only.

#### 2025-09-02

- Use [immutable releases](https://github.blog/changelog/2025-08-26-releases-now-support-immutability-in-public-preview/)?
  - **Tendency is yes**, need to get a better understanding about which tags are protected.
- Externalize test projects?
  - Would solve the issue for people running e.g. Scorecards against our repo.
  - Potentially avoids patching of VCS info.
  - Areas
    - Analyzer FunTests
    - Website
    - Examples (also see https://github.com/oss-review-toolkit/ort/issues/5701)
  - **Tendency is no**, rather optimize for developer experience than user experience in this specific case.
  - Ideas
    - Create a discussion FAQ entry which parts to exclude in security scans.
    - Commit configuration for a few well-know tools, so users get correctly configured security scans out of the box.
    - Increase existing Scorecards score, e.g. by adding a `SECURTIY.md` etc.
- Should we [remove `toolVersions` from `Environment`](https://github.com/oss-review-toolkit/ort/issues/10750)?
  - No objections.

#### 2025-07-22

- ~Discuss potential problems with `deleteOnExit()`.~
- [Reconsider](https://github.com/oss-review-toolkit/ort/pull/6037) Dependency Injection via Koin for ORT's configuration.
- Experiments with [Flox](https://flox.dev/).
- python-inspector again:
  - no response for a week: https://github.com/aboutcode-org/python-inspector/pull/237
  - no response for 3 weeks: https://github.com/aboutcode-org/python-inspector/issues/234
  - no response for 7 weeks: https://github.com/aboutcode-org/python-inspector/issues/229

#### 2025-07-15

- Ease configuring reporters to include verbatim instead of "normalized" license texts.
  - Related:
    - https://github.com/oss-review-toolkit/ort/pull/10479
    - https://github.com/oss-review-toolkit/ort/issues/9017
  - Idea: Maybe enrich SBOMs (a bit similar to [Parlay](https://github.com/snyk/parlay)) with re-extracted license texts.
- Consider using the GitHub API (for some ecosystems) to get "declared" licenses.
  - Also see [this Pub / Flutter issue](https://github.com/oss-review-toolkit/ort/issues/9960#issuecomment-3047874932).
  - How does `pub.dev` that the packaged / [included `LICENSE` file](https://dart.dev/tools/pub/publishing#prepare-your-package-for-publication) contains e.g. MIT text?
    - See https://github.com/dart-lang/pana/issues/1015.

#### 2025-06-24

- Decide on [making simple license mappings more strict](https://github.com/oss-review-toolkit/ort/pull/10334).

#### 2025-06-17

- Make a decision regarding license text/data providers.
  - https://github.com/oss-review-toolkit/ort/issues/9620
  - https://github.com/oss-review-toolkit/ort/pull/10479
  - Conclusion:
    - Name for provider: `LicenseFactProvider`
    - @mnonnenmacher will provide an updated example that returns LicenseFact objects instead of only strings to prepare for adding more properties later.
- Make a decision regarding includes.
  - https://github.com/oss-review-toolkit/ort/issues/10347
  - Conclusion: All participants agree that only adding includes as described in https://github.com/oss-review-toolkit/ort/issues/10347#issuecomment-2975312451 is sufficient for now.
- Make a decision regarding `ScannerRun` issues.
  - https://github.com/oss-review-toolkit/ort/pull/10475

#### 2025-06-03

- Discuss a workaround for https://github.com/oss-review-toolkit/ort/issues/6711.

#### 2025-05-20

- How to implement AI-powered Copyright filtering? (in [OCCTET](https://occtet.eu/) context)
  - Generate a `copyright-garbage.yml` file? Still needs `scan-result.yml` as the input.
    - This is the way to go for now.
  - Rewrite `scan-result.yml` with Copyrights filtered out?
  - Create a plugin interface for Copyright garbage filters?
- Agreement to aim for a strict split between data classes that resemble serialization models and mappings to ORT data models
  - A good example are the Node PM's `ModuleInfo.kt` files
    - Only one top-level data class with no member functions
    - No other top-level functions than those needed for deserialization
    - No ORT-specific code or imports
  - Probably add this to the contribution or development guide
  - Additional detekt / [Konsist](https://docs.konsist.lemonappdev.com/) checks maybe

#### 2025-05-06

- [Plugin id / display name refactorings](https://github.com/oss-review-toolkit/ort/pull/10190)
- Cleanup up examples vs config in `ort` and `ort-config` repos. Also see:
  - https://github.com/oss-review-toolkit/ort-config/issues/132
  - https://github.com/oss-review-toolkit/ort-config/issues/217

#### 2025-04-29

- Remove the "versions" plugin?
  - Maybe try https://github.com/bishiboosh/caupain for local usage instead?
- Discuss using [LicenseLynx for Java](https://github.com/oss-review-toolkit/ort/issues/10214).

#### 2025-04-15

- Discuss [Exclude binary license files to prevent reporter hang](https://github.com/oss-review-toolkit/ort/pull/10109).
  - Comments added to PR.
- Consider removing on-disk-caches in favor of only in-memory-caches (Yarn, Maven).
  - Try with in-memory cache only for Yarn to reduce usage of old DiskLru cache; eventually re-implement on-disk caching with other means if there are performance issues.
- Rename `helper-cli` to `cli-helper` to group with `cli`.
  - Yes.

#### 2025-03-25

- What should we do about the Python Inspector?
  - [PRs are not reviewed](https://github.com/aboutcode-org/python-inspector/pull/187)
  - [Open issues prevent us from upating](https://github.com/aboutcode-org/python-inspector/issues/173)
  - [Fork by Cariad](https://github.com/cariad-tech/python-inspector)
- Options to solve [issue with storing failed scan ersults](https://github.com/oss-review-toolkit/ort/issues/10054).

#### 2025-03-18

- How to proceed with the ["Project" suffix](https://github.com/oss-review-toolkit/ort/pull/9780)?
- Discuss [reporter types](https://github.com/oss-review-toolkit/ort/issues/10028).

#### 2025-03-04

- Agree on way forwards for package configuration version ranges https://github.com/oss-review-toolkit/ort/issues/9918
- Add new SPDX reporter which uses the SPDX java library.
  - at first: Produce similar output to the existing reporter
  - then: Produce also SPDX v2.3
  - Remove existing reporter later on if the new one is considered a replacement.

#### 2025-02-25

- Do we want to merge the [ORT Result Schema Reporter](https://github.com/oss-review-toolkit/ort/pull/9961)?
  - Basically yes, but maybe migrate to a top-level option similar to clikt's built-in `--generate-completion`.

#### 2025-02-11

- Plugin questions (@mnonnenmacher)
  - Should plugin constructors be internal to force use of the factory? -> yes
  - Should plugin descriptors move from the constructor to overrides inside the class? -> no
- Issue label vs types vs. templates (@sschuberth)
  - Enhancement vs. new feature

#### 2025-01-14

- Publishing of daily / nightly ORT snapshots.
  - Dropped the idea in favor of local builds.
- PR grooming:
  - https://github.com/oss-review-toolkit/ort/pull/5680
    - See https://github.com/oss-review-toolkit/ort/pull/5680#pullrequestreview-2549270181.

#### 2025-01-07

- Agreed to disclose if support requests (Slack, GitHub) are coming from a party any of us is getting paid for.
- PR grooming:
  - https://github.com/oss-review-toolkit/ort/pull/9487
    - @sschuberth replied, will move forward.

#### 2024-12-17

- Discuss a [License Text Provider API](https://github.com/oss-review-toolkit/ort/pull/9523#issuecomment-2507274466).
- Avoid the need for deep copies by [allowing `var` in model data classes](https://github.com/oss-review-toolkit/ort/pull/9525#discussion_r1870827125).
- BlackDuck integration:
  - Decide how to inject BlackDuck component curations (specify `externalId` or `purl`)
  - Options for doing funTest against non-public instance
- Discuss specific open PR (@tsteenbe) - should we do PR grooming?
  - https://github.com/oss-review-toolkit/ort/pull/9392
  - https://github.com/oss-review-toolkit/ort/pull/9271

#### 2024-12-03

#### 2024-11-26

- Used for backlog grooming ("Closed as part of backlog grooming. Feel free to comment if you would like to contribute to this.")
  - Finished!

#### 2024-11-19

- Used for backlog grooming ("Closed as part of backlog grooming. Feel free to comment if you would like to contribute to this.")
  - Sorted issues from oldest to newest, stopped at page 8, https://github.com/oss-review-toolkit/ort/issues/8278.

#### 2024-11-12

- Where to add the "Project" suffix in https://github.com/oss-review-toolkit/ort/pull/9392?
- Data model for https://github.com/oss-review-toolkit/ort/issues/9409.

#### 2024-11-05

- Proceed with https://github.com/oss-review-toolkit/ort/pull/9301.
- [Project vs package duplicates](https://github.com/oss-review-toolkit/ort/pull/6533), which one to remove / keep?

#### 2024-10-15

- Used for backlog grooming ("Closed as part of backlog grooming. Feel free to comment if you would like to contribute to this.")
  - Sorted issues from oldest to newest, stopped at page 6, https://github.com/oss-review-toolkit/ort/issues/7238.

#### 2024-10-08

- Setting SPDX's `licenseDeclared` e.g. for Go dependencies that have no metadata?
  - Yes, based on `RootLicenseMatcher`.
  - Additionally, the analyzer could query the GitHub API for "repository declared licenses" (which are actually licenses detected by [Licensee](https://github.com/licensee/licensee)).
- Should we have a "too many scan failures" heuristic for scanners? Also see [this discussion](https://github.com/oss-review-toolkit/ort/pull/8422#discussion_r1582640915).
  - Rather throw special exception from scanner implementation that generic heuristic on "client" side.
- Used for backlog grooming ("Closed as part of backlog grooming. Feel free to comment if you would like to contribute to this.")
  - Sorted issues from oldest to newest, stopped at page 6, https://github.com/oss-review-toolkit/ort/issues/6960.

#### 2024-09-24

- [Build ORT with Java 21](https://github.com/oss-review-toolkit/ort/pull/9134)
  - Postpone by at least one week to not cause migration efforts for this week's release, which contains important Bazel changes.
- Remove SPDX document file analyzer in favor of making the package list helper-cli an analyzer.
  - No, still required by Bosch. Better do another implementation based on the new SPDX Java library, similar to a [new SPDX reporter](https://github.com/oss-review-toolkit/ort/issues/5445#issuecomment-2333097093).
  - Also will be required by [BitBake support](https://github.com/oss-review-toolkit/ort/pull/8642).
- Cleanup of [teams](https://github.com/orgs/oss-review-toolkit/teams).
  - Proposal: Consolidate "Committers", "Contributes" and "core-devs" to just "devs".

#### 2024-09-17

- Discuss how to best represent projects which are part of a "workspace" in the analyzer result. As Project or as Package. See also node 
  managers.

#### 2024-09-10

- New API to download JDKs.
  - Expose version (and name) property to select JDK.
- Remove NexusIQ.
  - 90 day deprecation notice first, ask in community meeting.
- Work to maintain CVSS vectors.
  - Split severity into score and vector.

#### 2024-08-27

- Update on new plugin API: https://github.com/oss-review-toolkit/ort/pull/9002
- Used for backlog grooming ("Closed as part of backlog grooming. Feel free to comment if you would like to contribute to this.")
  - Sorted issues from oldest to newest, stopped at page 5, https://github.com/oss-review-toolkit/ort/issues/6668.

#### 2024-08-20

- Propagation of MDC context: https://github.com/oss-review-toolkit/ort/pull/9006
- New plugin API: https://github.com/oss-review-toolkit/ort/pull/9002

#### 2024-07-15

- Better documents requirements / conventions for `comment` fields in [`ort-config` curations](https://github.com/oss-review-toolkit/ort-config/tree/main/curations).
  - Maybe introduce a `reason` enum (similar to `*ResolutionReason`, with a default value of `OTHER` or `UNSPECIFIED`) and an optional `related_urls` array for more structure.
- Agreed to [drop support for old ScanCode versions](https://github.com/oss-review-toolkit/ort/issues/8881).
- Used for backlog grooming ("Closed as part of backlog grooming. Feel free to comment if you would like to contribute to this.")
  - Sorted issues from oldest to newest, stopped at page 5, https://github.com/oss-review-toolkit/ort/issues/6186.

#### 2024-07-08 (skipped)

- Skipped due to general unavailability of participants.

#### 2024-07-01

- Used for backlog grooming ("Closed as part of backlog grooming. Feel free to comment if you would like to contribute to this.")
  - Sorted issues from oldest to newest, stopped at page 4, https://github.com/oss-review-toolkit/ort/issues/5520.

#### 2024-06-24

- Used for backlog grooming ("Closed as part of backlog grooming. Feel free to comment if you would like to contribute to this.")
  - Sorted issues from oldest to newest, stopped at page 4, https://github.com/oss-review-toolkit/ort/issues/5081.

#### 2024-06-17

- Feedback for https://github.com/oss-review-toolkit/ort/pull/8691
- ...and https://github.com/oss-review-toolkit/ort/pull/8730
- Contributing [DOS package configuration provider](https://github.com/doubleopen-project/ort/tree/door/plugins/package-configuration-providers/dos) and [DOS scanner wrapper](https://github.com/doubleopen-project/ort/tree/door/plugins/scanners/dos)

#### 2024-06-10

- [Priority of package configuration provider](https://github.com/oss-review-toolkit/ort/blob/811daef3d35abb440a1ad044bcbf14738fc95767/model/src/main/resources/reference.yml#L42-L44).
- [Dynamically install the correct Node version](https://github.com/oss-review-toolkit/ort/issues/8715).
- Black Duck as advisor / vulnerability provider
  - See https://github.com/oss-review-toolkit/ort/issues/8739

#### 2024-06-03

- Feedback for https://github.com/oss-review-toolkit/ort-config/pull/186.
- Consolidate scan storages: https://github.com/oss-review-toolkit/ort/issues/8721
- Continue refinement.
  - Sorted issues from oldest to newest, stopped at https://github.com/oss-review-toolkit/ort/issues/4395.

#### 2024-05-27

- Used for backlog grooming ("Closed as part of backlog grooming. Feel free to comment if you would like to contribute to this.")
  - Sorted issues from oldest to newest, stopped at https://github.com/oss-review-toolkit/ort/issues/3904.

#### 2024-04-29

- Used for backlog grooming ("Closed as part of backlog grooming. Feel free to comment if you would like to contribute to this.")
  - Sorted issues from oldest to newest, stopped at https://github.com/oss-review-toolkit/ort/issues/3085.

#### 2024-04-08

- Heads up: More Cargo refactoring PRs upcoming to solve https://github.com/oss-review-toolkit/ort/issues/8480.
- Martin has ticket in sprint to continue working on solving Docker "race-condition" issues.

#### 2024-01-29

- Proceed with https://github.com/oss-review-toolkit/ort/pull/8152.
- Do we [finally](https://github.com/oss-review-toolkit/ort/issues/8187) want to officially support analyzing projects that are not under version control?

#### 2024-01-08

- Scanner API improvements
  - Teach `scanPackage` about the configured `sourceCodeOrigins`.
  - Make the global scanner configuration accessible from scanner implementations.
- Remove the [SpdxExpression.licenses()](https://github.com/oss-review-toolkit/ort/blob/979847bbb5a4558a7f8cbe2a7c5256600da913cb/utils/spdx/src/main/kotlin/SpdxExpression.kt#L114-L119) function as it makes it too easy to do "dangerous" things?
- Replace the `ort-config`'s [`curation` project](https://github.com/oss-review-toolkit/ort-config/tree/main/tools/curations) with a [script-based solution](https://github.com/doubleopen-project/policy-configuration/pull/63)?
- Allow key / value pair as license categories with arbitrary values, see [this](https://github.com/doubleopen-project/policy-configuration/pull/65/files).

#### 2023-12-18

- Discuss guidelines for `ort-config` contributions
  - https://github.com/oss-review-toolkit/ort-config/pull/154
  - https://github.com/oss-review-toolkit/ort-config/pull/156
- Discuss https://github.com/oss-review-toolkit/ort/issues/7921, in particular 
  - https://github.com/oss-review-toolkit/ort/pull/8026
  - https://github.com/oss-review-toolkit/ort/pull/8039

#### 2023-11-27

- Discuss how we could approach: https://github.com/oss-review-toolkit/ort/issues/7921

#### 2023-11-20

- Merge https://github.com/oss-review-toolkit/ort/pull/7853 despite theoretical Docker image issues?
- Don't let https://github.com/oss-review-toolkit/ort/pull/7888 linger around for too long.
- Continue https://github.com/oss-review-toolkit/ort/pull/7697.
- Let scanner wrapper implementations know what packages their have scanned in case of "monorepos".

#### 2023-10-30

- Where to [apply default values](https://github.com/oss-review-toolkit/ort/pull/7690#discussion_r1358327182) for advisor configuration?
- [Align](https://github.com/oss-review-toolkit/ort/pull/7673#discussion_r1354273339) `create(options: Options)` implementations.
- Get rid of [double `config`](https://github.com/oss-review-toolkit/ort/pull/7690/files#diff-01bbd0cb2e4bc60aa0000e11e5fe1f4e17e72669b1f9f2fa10dba4effa5ea024R376) nesting in ORT results for advisor / scanner configuration?
  - We should try to avoid constructs like `val frontendUrl = ortResult.scanner?.config?.config?.get("DOS")?.options?.get("frontendUrl")`, maybe by introducing a helper extension function (as a smooth transition to an `interface`-based API).

#### 2023-10-09

- Consider replacing `SourceCodeOrigin` with `List<KnownProvenance>`.
  - No, probably better to separate configuration names from class hierarchies.
- Discussion about Package manager implementations to [expose the types of packages they create as part of the API](https://github.com/oss-review-toolkit/ort/pull/7620#discussion_r1345450686).

#### 2023-09-18

- Maintain `orthw` and `helper-cli` in a single repo?

#### 2023-09-04

- Discuss [supplier / organization information](https://github.com/oss-review-toolkit/ort/issues/7449).
- How to [proceed with VCS location duplicates](https://github.com/oss-review-toolkit/ort/pull/6533)?
- How to [proceed with NuGet namespace generation](https://github.com/oss-review-toolkit/ort/pull/6046)?

#### 2023-08-30

- What should be the first SemVer of ORT (1.0.0 vs. 0.0.1)? Any particular commit to tag?
  - Go for "1.0.0", tag a recent commit, like the last one from the "release notes" in the [last Community Meeting](https://github.com/oss-review-toolkit/ort/wiki/ORT-Community-Meeting#2023-08-31)
- How to proceed with unit test failure in https://github.com/oss-review-toolkit/ort/pull/7397 due to conditional ScanCode CLI options?
- Discuss command to create a "flat" analyzer result: https://github.com/oss-review-toolkit/ort/pull/7305

#### 2023-08-21

- Heads up for https://github.com/oss-review-toolkit/ort/pull/7331; basically no objections, but send notice to HERE who might be affected via license curations.

#### 2023-07-24

- Can https://github.com/oss-review-toolkit/ort/issues/5681 be closed?

#### 2023-07-17

- Review PRs that migrate scanner results parsers to kotlinx-serialization
- Consolidate the `FileStorage` and `ProvenanceFileStorage` interfaces (`null` vs exception semantics)
  - Probably becomes void with https://github.com/oss-review-toolkit/ort/pull/7292
- Implementing [snippet choice](https://github.com/bosch-io/oss-review-toolkit/blob/nnobelis/snippet_choice/docs/snippet-choice.md)

#### 2023-07-10

- [New detected licenses appears for SPDX project with submodule](https://github.com/oss-review-toolkit/ort/issues/7231)
  - See https://github.com/oss-review-toolkit/ort/issues/7231#issuecomment-1629577276 for a summary of the issue and the proposed solution.

#### 2023-07-03

- Use https://github.com/kopykat-kt/kopykat?
  -> No general objections.

#### 2023-06-26

- Where to put extension functions? https://github.com/oss-review-toolkit/ort/pull/7180#discussion_r1238376009
  - No obvious single rule, continue to decide case by case.
  - Maybe try to group extension function by purpose, like already done in `GradleModelExtensions.kt`.
  - Probably avoid putting arbitrary extension functions into a single file, but rather put code into an existing `Utils.kt`.
- Should we explicitly return empty vulnerabilities? https://github.com/oss-review-toolkit/ort/pull/7196#discussion_r1241260223

#### 2023-06-19

- https://github.com/oss-review-toolkit/ort/pull/7129
- https://github.com/oss-review-toolkit/ort/pull/7127#discussion_r1229177619

#### 2023-06-12

- Try to switch to the legacy Docker again in order to work around the current disk space issues in the functional tests.
- Ideas for an Amazon S3-based (scan) storage implementation
  - Probably requires code clean-ups first
    - Configure storages only once
    - https://github.com/oss-review-toolkit/ort/issues/6603

#### 2023-06-05

- CI fails due to [insufficient disk space for Docker runs](https://github.com/oss-review-toolkit/ort/actions/runs/5174108875/jobs/9320056553#step:1:41)
- Review of
  - https://github.com/oss-review-toolkit/ort/pull/7068 -> @sschuberth
  - https://github.com/oss-review-toolkit/ort/pull/7078 -> @mnonnenmacher

#### 2023-05-22

- Style: `fromUrl()` vs `forUrl()`
  -> Makes sense to have the differentiation
- Serialize resolved curation providers with empty curations? https://github.com/oss-review-toolkit/ort/blob/c14dee77330585cbcc41ce62a43d9e3a85ada07c/model/src/main/kotlin/ResolvedConfiguration.kt#L84
  -> Keep them for explicitness

#### 2023-04-17

- Snippet scanner model changes (https://github.com/oss-review-toolkit/ort/pull/6791)

#### 2023-03-20

- ORT Result API / [abstraction](https://github.com/oss-review-toolkit/ort/issues/5991)
  - Dependency Tree vs. Graph (https://github.com/oss-review-toolkit/ort/issues/3825)

#### 2023-03-06

* New GoMod [issue](https://github.com/oss-review-toolkit/ort/issues/6615) to look at.
* How to move forward with (configurable advisor plugins)[https://github.com/oss-review-toolkit/ort/pull/6613]?

#### 2023-02-26

* Maven caching needs fixing
  * Consider changes to `init.gradle`
  * Do not cache remote artifacts for unknown extensions
* [Allow project / package "duplicates" with the same VCS location](https://github.com/oss-review-toolkit/ort/pull/6533)

#### 2023-02-20

* Allow to [limit scan storage providers to packages](https://github.com/oss-review-toolkit/ort/issues/6460#issuecomment-1423253834) (not projects)
  * Make scan storage providers take an "entitity" enum similar to like the `ScannerCommand` used to
* How to proceed with failing CI in https://github.com/oss-review-toolkit/ort/pull/6489?
  * Maven artifact caching issues were found and fixed

#### 2023-02-06

- Give curation providers access to more metadata than just the package's `Identifier`: https://github.com/oss-review-toolkit/ort/pull/6387
- Agree on how to fix https://github.com/oss-review-toolkit/ort/issues/3289.

#### 2023-01-16

- Separating & Re-applying curations for specific providers (see this [comment](https://github.com/oss-review-toolkit/ort/issues/6188#issuecomment-1382005232))
- Automated releases

#### 2023-01-09

- Enable conventional commits (via https://github.com/conventional-changelog/commitlint)
- Discuss curation provider configuration (https://github.com/oss-review-toolkit/ort/pull/6308)

#### 2022-12-19

- Stop using a `SortedSet` in `ProjectAnalyzerResult` (https://github.com/oss-review-toolkit/ort/pull/6244)

#### 2022-11-28

- Release strategy
  - Decide for a module that can be moved to an independent repository for testing release automation.
    - Let's use https://github.com/oss-review-toolkit/ort/tree/main/clients/scanoss
    - Use [dependency substitution to substitute an external module dependency with a project dependency](https://docs.gradle.org/current/userguide/resolution_rules.html#sub:module_to_project_substitution)
  - Try out https://github.com/renovatebot/renovate

#### 2022-11-21

- Should we do [extract conventional namespaces for NuGet](https://github.com/oss-review-toolkit/ort/pull/6046)?
  - Tendency yes, but probably use al but last component for namespace.

#### 2022-11-14

- Discuss how [dependency injection with Koin](https://github.com/oss-review-toolkit/ort/pull/6037) looks like
  - Should we share all of `OrtConfiguration` or only / also tool-specific config classes?

#### 2022-11-07

- Ok to merge https://github.com/oss-review-toolkit/ort/pull/6030?
  - Yes
- Poll about [handling Copyright statements without owner as unprocessed](https://github.com/oss-review-toolkit/ort/pull/6022/commits/c2a0c198e2f6252194f7d0b5130b400ee5b547d8).
  - Clarify how Copyright statements without owners should legally be handled.
- Warn if no `provenanceStorage` is configured?
  - Maybe also warn / hint about local storages in general?
- More reviews from Bosch side needed.
  - Noted.
