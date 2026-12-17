> [!NOTE]
> Meetings have moved from Teams to Zoom, please see the updated link below!

The ORT community hosts a [weekly meeting](https://zoom-lfx.platform.linuxfoundation.org/meeting/93247904409?password=ddf7619f-1e82-4945-9107-b897207e0c70) on [Thursdays, 10.00 - 11.00 CET](https://zoom-lfx.platform.linuxfoundation.org/meetings/ort), that are open to any interested party.

An important goal of these meetings is to share and align on the ideas for the future development of ORT, and to maintain a [community roadmap](https://github.com/orgs/oss-review-toolkit/projects/3/views/1). Also, e.g. open pull requests may be discussed where verbal communication might be more expedient than the usual textual conversation.

To shape these meetings efficient, the aim is to have an agenda before each meeting, and stick to the agenda topics before discussing anything else. In general, for support questions please prefer to reach out to the [ORT community on Slack](http://slack.oss-review-toolkit.org).

### Future Topics

- Set [processed declared licenses to NONE](https://github.com/oss-review-toolkit/ort/issues/2852) instead of empty. (@sschuberth)
- How to deal with files like [this](https://github.com/jslicense/spdx-correct.js/blob/0bf80b1c488d42759ead43a23b16741b782433b6/test.js) that contain license lists? (@sschuberth)
- Allowing [curating of copyright holders](https://github.com/oss-review-toolkit/ort/issues/4519). (@tsteenbe)
- [Replace license URLs with SWH content hashes](https://github.com/oss-review-toolkit/ort/pull/5259). (@sschuberth)

### Meeting Minutes

#### 2027-01-07 (planned)

- First meeting after Christmas break.

#### 2026-12-10 (last meeting in 2026)

- Release Notes for version [101.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/101.0.0).

#### 2026-12-03

- Release Notes for version [99.3.0](https://github.com/oss-review-toolkit/ort/releases/tag/99.3.0).
- Release Notes for version [100.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/100.0.0).

#### 2026-11-26

- Release Notes for version [99.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/99.2.0).
- Does anyone actually make use of the [TransformResultCommand](https://github.com/oss-review-toolkit/ort/blob/55c1a650375549e644407368153127449ac34cdf/cli-helper/src/main/kotlin/commands/TransformResultCommand.kt)?
- Should we [use PURLs for CycloneDX `bom-ref`s](https://github.com/oss-review-toolkit/ort/issues/10125)?
- Can we switch CycloneDX to schema version 1.7 and drop support for 1.6 and below?

#### 2026-11-19

- Release Notes for version [99.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/99.1.0).
- Discussion on how to move forward with [FossID integration](https://github.com/oss-review-toolkit/ort/issues/12792).
- Ask to continue reviewing the [PEP 751 lockfiles PR](https://github.com/oss-review-toolkit/ort/pull/12537).

#### 2026-11-12

- Release Notes for version [99.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/99.0.0).

#### 2026-11-05

- Release Notes for version [98.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/98.0.0).

#### 2026-10-29

- Release Notes for version [97.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/97.2.0).
- Release Notes for version [97.3.0](https://github.com/oss-review-toolkit/ort/releases/tag/97.3.0).

#### 2026-10-22

- Release Notes for version [97.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/97.1.0).

#### 2026-10-15

- Release Notes for version [97.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/97.0.0).
- Coming evaluator rule for snippets, please review: https://github.com/oss-review-toolkit/ort/pull/12598

#### 2026-10-08

- Release Notes for version [96.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/96.0.0).
- No update from Bosch regarding the use of Bower yet, they will continue to check.

#### 2026-10-01

- Release Notes for version [95.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/95.0.0).
- Discussion about configurable Disco API URL [#12257](https://github.com/oss-review-toolkit/ort/pull/12257).

#### 2026-09-24

- Release Notes for version [94.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/94.1.0).
- Release Notes for version [94.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/94.2.0).
- Can we drop the Bower package manager? It's deprecated and has vulnerable dependencies. (@sschuberth)
  - No one in the call mentioned that they still need Bower, Bosch will check if they still need it.
- https://github.com/oss-review-toolkit/ort/pull/12505 (@oheger)
  - The situation with React Native has some similarities to Pub/Flutter projects, so the Pub implementation might provide some help with fixing the issues with React Native.

#### 2026-09-17

- Release Notes for version [94.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/94.0.0).

#### 2026-09-10

- Release Notes for version [93.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/93.0.0).
- Introduction of AI policy: https://github.com/oss-review-toolkit/ort/blob/main/AI_POLICY.md
- Remove support for archived https://github.com/jpeddicord/askalono.git? :arrow_right: No objections.
- Status of the discussion to eventually outsource the `SpdxDocumetnFile` analyzer (see [this PR](https://github.com/oss-review-toolkit/ort/pull/12253) as the trigger).

#### 2026-09-03

- Release Notes for version [92.6.0](https://github.com/oss-review-toolkit/ort/releases/tag/92.6.0).
- Adding a `builtAt` timestamp when the package was built. (@tsteenbe)
- Adding policy conformance besides policy violation so it possible to display pass messages if a project is in compliance with organization points. Background is trying to implement repository badges with ORT. (@tsteenbe)
- Reminder to chime in to the [AI policy discussion](https://github.com/oss-review-toolkit/ort/pull/12343).

#### 2026-08-27

- Release Notes for version [92.5.0](https://github.com/oss-review-toolkit/ort/releases/tag/92.5.0).
- ORT has been exempted from default Maven Central publishing limits. Custom monthly publishing limits in place now are: 10 releases, 850 MB, 50240 files
- [AI policy](https://github.com/oss-review-toolkit/ort/pull/12343) is in draft for review.

#### 2026-08-20 (first meeting after summer break)

- Release Notes for version [91.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/91.2.0).
- Release Notes for version [92.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/92.0.0).
- Release Notes for version [92.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/92.1.0).
- Release Notes for version [92.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/92.2.0).
- Release Notes for version [92.3.0](https://github.com/oss-review-toolkit/ort/releases/tag/92.3.0).
- Release Notes for version [92.4.0](https://github.com/oss-review-toolkit/ort/releases/tag/92.4.0).
- Agreement to proceed with a new [lockfile-based Python analyzer](https://github.com/oss-review-toolkit/ort/issues/12143#issuecomment-5343822097).
- The history different use-cases for the `SpdxDocumentFile` analyzer are [difficult to handle](https://github.com/oss-review-toolkit/ort/pull/12253#issuecomment-5295875547). Consider removing `SpdxDocumentFile` as a core plugin from ORT, and let Bosch / CARIAD take over maintenance internally.

#### 2026-07-16 (last meeting before summer break)

- Release Notes for version [91.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/91.1.0) (The Porsche 911 edition :wink:).
- While there are no community meetings during the summer break, it does not necessarily mean there will be no ORT releases.

#### 2026-07-09

- Release Notes for version [91.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/91.0.0).
- Release Notes for version [91.0.1](https://github.com/oss-review-toolkit/ort/releases/tag/91.0.1).
- Concept extending Advisor to [collect health metrics](https://github.com/oss-review-toolkit/ort/issues/12117).

#### 2026-07-02

- Release Notes for version [90.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/90.0.0).
- New feature for NPM: Make the version configurable
  - To clarify:
    - Should Node or NPM be configurable?
    - Why exactly does [Corepack](https://nodejs.org/download/release/v19.9.0/docs/api/corepack.html#supported-package-managers) not work here? Also see "How does Corepack interact with npm"?
    - Why does [engines](https://docs.npmjs.com/cli/v7/configuring-npm/package-json#engines) not work?
    - Maybe use `fnm` instead of `nvm`?
- Discuss / agree on naming questions of the upcoming "new license text curations" feature, see
  - https://github.com/oss-review-toolkit/ort/pull/12086
  - https://github.com/oss-review-toolkit/ort/pull/12086#issuecomment-4859459646

#### 2026-06-25

- Release Notes for version [89.3.0](https://github.com/oss-review-toolkit/ort/releases/tag/89.3.0).

#### 2026-06-18

- Release Notes for version [89.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/89.1.0).
- Release Notes for version [89.1.1](https://github.com/oss-review-toolkit/ort/releases/tag/89.1.1).
- Release Notes for version [89.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/89.2.0).
- Update on [VC-migration](https://github.com/oss-review-toolkit/ort/pull/11961) at Bosch.
  - If v1 and v3 support are needed in parallel, we should have _one_ advisor with an option to support both, to avoid plugin ID naming changes for users.
- How to deal with new [Maven Central publishing limits](https://central.sonatype.org/publish/maven-central-publishing-limits/), ORT exceeds the free limits already: 
<img width="1565" height="472" alt="image" src="https://github.com/user-attachments/assets/f018813a-ec27-4a22-b12a-d50735bfc38b" />

- With ORT now having a [Breaking Change Policy](https://github.com/oss-review-toolkit/ort/wiki/Breaking-Change-Policy), we should discuss how to handle breaking changes going forward - specifically, when they are justified, when a backwards-compatible implementation is preferable, and when a change should be avoided altogether if it isn't strictly necessary.
  - Follow-up on [core dev](https://github.com/oss-review-toolkit/ort/wiki/Core-Developer-Meeting) / [TSC](https://github.com/oss-review-toolkit/ort/wiki/TSC-Meeting) level needed.
- ScanCode regression about [missing Copyright holders](https://github.com/aboutcode-org/scancode-toolkit/issues/5125).

#### 2026-06-11

- Release Notes for version [89.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/89.0.0).
- Should we continue to support VulnerableCode API v1 in parallel to v3? :arrow_right: Postpone by a week to evaluate needed test changes and give Bosch more time to migrate.
- SPDXDocument package manager - linking is now by default dynamic but shouldn't we change this to static to be more on the safe side? (@tsteenbe) :arrow_right: Probably solve via a plugin option.
- What provenance to use for snippet scanners?
  - [FossId always uses (incomplete) `ArtifactProvenance`](https://github.com/oss-review-toolkit/ort/blob/db57349de69b9008d6c7bd4e707d0214e4e1a234/plugins/scanners/fossid/src/main/kotlin/FossIdScanResults.kt#L325). :arrow_right: Seems to be correct.
  - [SCANOSS always uses (incomplete) `RepositoryProvenance`](https://github.com/oss-review-toolkit/ort/blob/a86b3a167a7f2c18974f42fd1bd2a51f1968964b/plugins/scanners/scanoss/src/main/kotlin/ScanOssResultParser.kt#L158-L160). :arrow_right: Probably change the snippet model to not use provenance at all, but "loose" URL / VCS info.

#### 2026-06-04

- Release Notes for version [87.3.0](https://github.com/oss-review-toolkit/ort/releases/tag/87.3.0).
- Release Notes for version [88.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/88.0.0).
- Status of the "Optionally set SPDX `licenseConcluded` to ORT's effective license" [PR](https://github.com/oss-review-toolkit/ort/pull/11131); users seem to want the feature.

#### 2026-05-28

- Release Notes for version [87.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/87.2.0).

#### 2026-05-21

- Release Notes for version [85.1.1](https://github.com/oss-review-toolkit/ort/releases/tag/85.1.1).
- Release Notes for version [86.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/86.0.0).
- Release Notes for version [87.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/87.0.0).
- Release Notes for version [87.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/87.1.0).
- Loss of version / revision information for ScanOSS snippet findings: https://github.com/oss-review-toolkit/ort/issues/11853
- Declared licenses for Bazel packages (@nnobelis) -> Issue created for the suggested solution https://github.com/oss-review-toolkit/ort/issues/11866

#### 2026-05-14

Skipped due to public holiday in Germany and elsewhere.

#### 2026-05-07

- Release Notes for version [85.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/85.1.0).
- How to limit analysis + scanning of project source:
  - to a VCS path
  - to non-recursive cloning
- Snippet scanner discussions
  - [Filing snippets for full-file SCANOSS matches?](https://github.com/oss-review-toolkit/ort/pull/11780#issuecomment-4378609587)
  - [Enrich packages / dependencies found by the analyzer with those found by a snippet scanner](https://github.com/oss-review-toolkit/ort/issues/4088)
- [Excluding arbitrary transitive dependencies](https://github.com/oss-review-toolkit/ort/issues/3537)
  - If needed for optional dependencies, [do we get these right](https://github.com/oss-review-toolkit/ort/issues/11782)?
  - Note that ORT currently [does not generally support platform-specific dependencies](https://github.com/oss-review-toolkit/ort/issues/4013).

#### 2026-04-30

- Release Notes for version [84.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/84.1.0).
- Release Notes for version [84.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/84.2.0).
- Release Notes for version [85.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/85.0.0).
- Semver version range matching excluding pre-releases vs. GO package version string formats: https://github.com/oss-review-toolkit/ort/issues/11708#issue-4281921556
- Status of the Yarn2 implementation and planning
  - See https://github.com/oss-review-toolkit/ort/pull/11208.

#### 2026-04-23

Skipped due to parallel [OCX conference](https://www.ocxconf.org/event/2026/summary).

#### 2026-04-16

- Release Notes for version [84.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/84.0.0).

#### 2026-04-09

- Release Notes for version [83.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/83.1.0).
- Setting Concluded license field at package level automatically, see https://github.com/oss-review-toolkit/ort/pull/11131 (@tsteenbe)
- Asking people to share experiences with [Provenant](https://github.com/mstykow/provenant), a drop-in replacement for ScanCode, written in Rust.

#### 2026-04-02

- Release Notes for version [83.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/83.0.0).
- Release Notes for version [83.0.1](https://github.com/oss-review-toolkit/ort/releases/tag/83.0.1).
- Release Notes for version [83.0.2](https://github.com/oss-review-toolkit/ort/releases/tag/83.0.2).
- Option to push CycloneDX reports directly to DependencyTrack?
  - Do not "hack" this into the existing file-based CycloneDX reporter.
  - Maybe do a separate DependencyTrack reporter for convenience.

#### 2026-03-26

Skipped due to parallel [OpenChain & Friends event](https://openchainproject.org/news/2025/12/09/openchain-and-friends-2026).

#### 2026-03-19

- Release Notes for version [82.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/82.2.0).

#### 2026-03-12

- Release Notes for version [82.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/82.0.0).
- Release Notes for version [82.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/82.1.0).
- We should take a look at [SWHID](https://archive.softwareheritage.org/browse/search/) again to see how they could be useful for ORT.
  - Linking to scanned files maybe?
- Disvussion about [customizing CycloneDX properties](https://github.com/oss-review-toolkit/ort/issues/11559).
  - Ideally, we get project versions from the ORT model automatically into the SBOM and would not have the need to override them.
- Ask to move the [PR for preemptive HTTP authentication](https://github.com/oss-review-toolkit/ort/pull/11413) forward.

#### 2026-03-05

- Release Notes for version [81.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/81.0.0).
- Help with [upgrading Maven](https://github.com/oss-review-toolkit/ort/pull/11234).
  - @oheger-bosch will try to look into the migration.
- Does [deducing SPDX package types from PURL](https://github.com/oss-review-toolkit/ort/pull/11517) break things for e.g. Bosch?
  - @MarcelBochtler will investigate (via their ORT Server database).
- Discussing that [using NuGet scopes for package grouping](https://github.com/oss-review-toolkit/ort/pull/11466) is the wrong appraoch, vote for [excluding packages by pattern](https://github.com/oss-review-toolkit/ort/issues/3537) instead.

#### 2026-02-26

- Release Notes for version [80.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/80.0.0).
- PURL <-> ORT ID conversion / round-trips are currently problematic:
  - PURL types are generally case-insensitive (only the canonical form is lowercase).
  - Proposal: Make ORT ID comparison case-insensitive WRT the type only, too.
- Talking about [this proposal](https://github.com/oss-review-toolkit/ort/issues/11459#issuecomment-3930266732) it was agreed to give the approach to implement a special package curation provider for "global" declared licnese mappings a try.
- @tsteenbe will file an issue about effective licenses not showing of for all packages in the WebApp report, probably due to a problem with the evaluated model format.

#### 2026-02-19

- Release Notes for version [79.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/79.1.0).
- Status of https://github.com/oss-review-toolkit/ort/pull/11351?
  - @nnobelis will check.
- How to continue with https://github.com/oss-review-toolkit/ort/pull/11122?
  - See [this comment](https://github.com/oss-review-toolkit/ort/pull/11413/changes#r2826758161).

#### 2026-02-12

- Release Notes for version [79.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/79.0.0).
- Upcoming PNPM fix.

#### 2026-02-05

Skipped due to unavailability of maintainers.

#### 2026-01-29

- Release Notes for version [78.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/78.0.0).
- Moderation for next week?
  - @mnonnenmacher will moderate and do the ORT release.
- Try to progress with the dependency cycle checks (done centrally in the dependency graph / handler).

#### 2026-01-22

- Release Notes for version [77.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/77.0.0).
- Discussing Java 25 LTS migration; there seem to be no objections, and we should give it a try.
  - Think about adding hints for users that did not configure the `javaVersion` for analyzing Java projects yet.
  - After some investigation, Java 25 migration will probably not happen before Gradle 9.4.0 and Kotlin 2.3.20 due to limitations.

#### 2026-01-15

- Release Notes for version [76.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/76.0.0).
- Outlook at new WebApp features. (@tsteenbe)

#### 2026-01-08 (first meeting after Christmas break)

- Release Notes for version [74.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/74.1.0).
- Release Notes for version [75.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/75.0.0).
- Update on ongoing docs improvements. (@tsteenbe)

#### 2025-12-18 (last meeting before Christmas break)

- Release Notes for version [74.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/74.0.0).

#### 2025-12-11

- Release Notes for version [72.3.0](https://github.com/oss-review-toolkit/ort/releases/tag/72.3.0).
- Release Notes for version [73.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/73.0.0).

#### 2025-12-04

- Release Notes for version [72.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/72.1.0).
- Release Notes for version [72.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/72.2.0).
- Remove / relax the [check for non-existing license categories](https://github.com/oss-review-toolkit/ort/blob/da064266b5db36ffc2e7290b02bd24b34ae943ba/model/src/main/kotlin/licenses/LicenseClassifications.kt#L89-L98).
- ORT Business Users Working Group [proposal](https://github.com/oss-review-toolkit/ort-governance/issues/43).

#### 2025-11-27

- Release Notes for version [72.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/72.0.0).
- Release Notes for version [72.0.1](https://github.com/oss-review-toolkit/ort/releases/tag/72.0.1).
- New analyzer input format: https://github.com/oss-review-toolkit/ort/issues/10182
- Ability to create a policy rule that triggers only once for each package license, regardless of its LicenseSource (CONCLUDED, DECLARED, or DETECTED). Think of a `LicenseView.ONLY_EFFECTIVE` @tsteenbe

#### 2025-11-20

- Release Notes for version [71.4.0](https://github.com/oss-review-toolkit/ort/releases/tag/71.4.0).
- Release Notes for version [71.5.0](https://github.com/oss-review-toolkit/ort/releases/tag/71.5.0).
- Is there really a need to replace URLs already in the analyzer?
  - https://github.com/oss-review-toolkit/ort/issues/6698#issuecomment-1534331917
  - https://github.com/oss-review-toolkit/ort/issues/8127#issuecomment-1932490138
  - None of the participants are aware of a use case.
  - For anyone who needs to replace URLs already in the analyzer, the recommendation is to create a custom [`PackageCurationProvider` plugin](https://github.com/oss-review-toolkit/ort/blob/main/plugins/package-curation-providers/api/src/main/kotlin/PackageCurationProvider.kt) that replaces URLs dynamically, similar to how [the new `SpringPackageCurationProvider` creates dynamic curations](https://github.com/oss-review-toolkit/ort/pull/11102).
- Introduction to SOSEF project - government grant for ORT/Erlang Ecossytem Foundation (@tsteenbe, @maennchen)
  - Milestone 1: Develop ORT CI/CD integration for Forgejo providing organizations using Forgejo as sovereign code platform with an open source management  (delivery date December 5, 2025)
  - Milestone 2: Improve ORT’s web application report and docs making the findings more understandable and actionable. (delivery date January 20, 2026)
  - Milestone 3: Refactor the outdated and incomplete Rebar SBoM plugin to produce accurate and comprehensive CycloneDX SBOMs (delivery date December 5, 2025)
  - Milestone 4: Refactor the outdated and incomplete Mix SBoM task to produce accurate and comprehensive CycloneDX SBOMs. (delivery date December 5, 2025)
  - Milestone 5: Create a standalone executable from Milestone 3 so that SBoMs can be produced without bootstrapping a complete Erlang runtime environment. (delivery date December 20, 2025)
  - Milestone 6: Create a standalone executable from Milestone 4 so that SBoMs can be produced without bootstrapping a complete Elixir runtime environment. (delivery date December 20, 2025)
  - Milestone 7: Build an ORT Analyzer Plugin which ingests SBoM Information generated by Milestone 5 & 6 and maps to ORT internal data structures. (delivery date January 20, 2026)
  - Milestone 8: Improve generation of standalone executable of Milestones 5 & 6 to minimize dependencies, complexity and attack surface (delivery date February 7, 2026)
  - Milestone 9: Ort Analyzer for Gleam TOML (delivery date February 7, 2026)

#### 2025-11-13

- Release Notes for version [71.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/71.2.0).
- Release Notes for version [71.3.0](https://github.com/oss-review-toolkit/ort/releases/tag/71.3.0).

#### 2025-11-06

- Release Notes for version [71.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/71.1.0).
- Head-up on Jackson 3 migration
  - Needs https://github.com/square/retrofit/pull/4552.
  - Port FossID client [to KxS](https://github.com/oss-review-toolkit/ort/issues/3904) anyone?
- AboutCode [proposal](https://docs.google.com/document/d/1VXacek0nwV11SSmIHgVhwYev3bbKIiyB/edit?usp=sharing&ouid=116036567504004930861&rtpof=true&sd=true) for forming a maintainer group for python-inspector/nuget-inspector (@tsteenbe)

#### 2025-10-30

- Release Notes for version [71.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/71.0.0).
- Release Notes for version [71.0.1](https://github.com/oss-review-toolkit/ort/releases/tag/71.0.1).
- Let's talk about potential [UV package manager support](https://github.com/oss-review-toolkit/ort/issues/11027).
- How does cargo authentication currently work?
- python-inspector issues with 0-byte WHL / ZIP files.

#### 2025-10-23 (skipped)

Participants are at [Code & Compliance summit](https://www.eclipse-foundation.events/event/Code-and-compliance-Community-Day-2025/agenda-at-glance) or on vacation.

#### 2025-10-16

- Release Notes for version [70.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/70.1.0).
- Please help testing [variant-aware dependency comparison for the GradleInspector](https://github.com/oss-review-toolkit/ort/pull/10979).
  - Should resolve https://github.com/oss-review-toolkit/ort/issues/9763.
- Can `Sw360Storage` and `Sw360PackageCurationProvider` be removed?
  - Is anyone even using them?
  - They block the upgrade to Jackson 3 due to `HttpClientConfig.withObjectMapper()`.
  - What about `UploadResultToSw360Command`?
  - Removal agreed, [cross-post on SW360 Slack](https://sw360chat.slack.com/archives/C68C2RYS3/p1760603646965789).

#### 2025-10-09

- Release Notes for version [70.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/70.0.0).
- Release Notes for version [70.0.1](https://github.com/oss-review-toolkit/ort/releases/tag/70.0.1).
- Maybe revisit the decision to [hard-code the `GOPROXY` to `direct`](https://github.com/oss-review-toolkit/ort/blob/e2dd087265739132ec7f98da3b778d711b3a9837/plugins/package-managers/go/src/main/kotlin/GoMod.kt#L67) to support corporate proxies.

#### 2025-10-02

- Release Notes for version [69.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/69.1.0).
- Update on the status of CARIAD's Optima dashboard / SCANOSS snippet handling by @heliocastro.
- Ad-hoc demo from @porsche-rishisaxena about Porsche's FOSSIE legal workflow tool.

#### 2025-09-25

- Release Notes for version [69.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/69.0.0).
- @pepper-jk to discuss open points in https://github.com/oss-review-toolkit/ort/pull/10575.
- Grant proposals - @tsteenbe has drafted two proposals 1) Sovereign Tech agency to fund Forgejo CI/CD + Erlang analyzers and 2) NLnet to fund work on python-inspector. People interested to learn more contact @tsteenbe
- Do users actually configure non-default `LicenseFilePatterns`?
  - Apparently not.

#### 2025-09-18

- Release Notes for version [68.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/68.2.0).
- Status of python-inspector and nuget-inspector
  - The community expressed concerns again about the maintenance status of those projects. They are very important for ORT users but unfortunately the maintainers are not very active and it is hard to get feedback on issues or pull requests.

#### 2025-09-11

- Release Notes for version [67.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/67.1.0).
- Release Notes for version [68.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/68.0.0).
- Release Notes for version [68.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/68.1.0).
- Discussion about adding more metadata to package curations, like author, requestor, approver, owner etc.

#### 2025-09-04 (first meeting after summer break)

- Release Notes for versions [66.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/66.0.0), [66.0.1](https://github.com/oss-review-toolkit/ort/releases/tag/66.0.1), [66.0.2](https://github.com/oss-review-toolkit/ort/releases/tag/66.0.2), [66.0.3](https://github.com/oss-review-toolkit/ort/releases/tag/66.0.3), [66.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/66.1.0), [67.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/67.0.0).
- Update from @pepper-jk about the status on the "non-repository input" topic
  - Please start reviewing https://github.com/oss-review-toolkit/ort/pull/9872.
  - Will also move https://github.com/oss-review-toolkit/ort/pull/10575 to non-draft status.

#### 2025-07-31 (last meeting before summer break)

- Release Notes for version [64.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/64.1.0).
- Release Notes for version [65.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/65.0.0).
- Pointing out https://github.com/org-metaeffekt/metaeffekt-scancode-service, e.g. to monitor ScanCode progress.
  - It also [maintains more part of Copyright statements](https://github.com/org-metaeffekt/metaeffekt-scancode-service/blob/main/src/scancode_extensions/allrights_plugin.py).
- Summer break during the whole of August 😎

#### 2025-07-24

- Release Notes for version [63.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/63.1.0).
- Release Notes for version [63.1.1](https://github.com/oss-review-toolkit/ort/releases/tag/63.1.1).
- Release Notes for version [64.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/64.0.0).
- Should we [upgrade the Android SDK](https://github.com/oss-review-toolkit/ort/pull/10610) (and manager)?
  - Check if at least Java 17 is still supported, as requested by @thomasscheer.
- Updates on the topic of [supporting local provenance](https://github.com/oss-review-toolkit/ort/issues?q=is%3Apr+is%3Aopen+author%3Apepper-jk).
  - @pepper-jk will only be available for at most 6 weeks to work on the topic.
  - Please participate in the review / discussion or at least leave 👍🏻 to allow for prioritizing the topic.

#### 2025-07-17

- Release Notes for version [63.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/63.0.0).
- Discussion about https://github.com/oss-review-toolkit/ort/issues/9405
  - Ensure that with `ort.analyzer.skipExcluded = true` and a `devDependencies` scope exclude also `pnpm install` omits `devDependencies`.
  - Who needs to get `devDependencies` anyway? Some use-cases do, like security- instead of license-compliance.
- ORT Server discussion about [abstracting Keycloak authentication and role management](https://github.com/eclipse-apoapsis/ort-server/issues/504).

#### 2025-07-10

- Release Notes for version [62.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/62.1.0).
- Release Notes for version [62.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/62.2.0).

#### 2025-07-03

- Release Notes for version [62.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/62.0.0).
- How do deal with (potential) python-inspector upstream issues?
  - See e.g. https://github.com/oss-review-toolkit/ort/issues/10520.

#### 2025-06-26

- Release Notes for version [61.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/61.2.0).
- Should ORT config be parsed in strict instead of lenient mode?
  - That way unknown / unused properties would not be ignored, which helps to identify typos in valid properties.
  - Outcome: Keep parsing in lenient mode to allow sharing config between ORT versions, but make `ort config --check-syntax <file>` strict.
- Sharing some background info about SPDX 2.2.x vs. 2.3 issues, see https://github.com/oss-review-toolkit/ort/pull/10512 and reviving https://github.com/oss-review-toolkit/ort/pull/7839.
- How to proceed with python- and nuget-inspector issues / PRs not being merged / reviewed?
  - @tsteenbe can probably help as he's joining AboutCode.
  - Propose @heliocastro to become a maintainer.
- Discussion about applying (additional) curations in the evaluator
  - See https://github.com/oss-review-toolkit/ort/issues/6188.

#### 2025-06-19

- Release Notes for version [61.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/61.1.0).

#### 2025-06-12

- Release Notes for version [61.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/61.0.0).

#### 2025-06-05

- Release Notes for version [60.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/60.0.0).
- [Discussion](https://github.com/oss-review-toolkit/ort/issues/10347#issuecomment-2943267172) about the concept of `includes`.
- Discussion about the [`python-inspector` upgrade](https://github.com/oss-review-toolkit/ort/pull/10088) and remaining issues.

#### 2025-05-29 (skipped)

Skipped due to national holiday in Germany and other countries.

#### 2025-05-22

- Release Notes for version [59.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/59.2.0).
- Release Notes for version [59.3.0](https://github.com/oss-review-toolkit/ort/releases/tag/59.3.0).
- Discussion about [adding the concept of `include`s to ORT](https://github.com/oss-review-toolkit/ort/issues/10347)
  - A [summary](https://github.com/oss-review-toolkit/ort/issues/10347#issuecomment-2900457379) will be added to the issue by @nnobelis.

#### 2025-05-15

- Release Notes for version [58.0.1](https://github.com/oss-review-toolkit/ort/releases/tag/58.0.1).
- Release Notes for version [59.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/59.0.0).
- Release Notes for version [59.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/59.1.0).

#### 2025-05-08

- Release Notes for version [58.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/58.0.0).
- [Document the working](https://github.com/oss-review-toolkit/ort/issues/10292) of the *Analyzer's* `skipExcluded` option.
- Discuss [ways](https://github.com/oss-review-toolkit/ort/issues/6581#issuecomment-2862355721) to deal with (bogus) PostgreSQL constraint violations.

#### 2025-05-01 (skipped)

Skipped due to national holiday in Germany and other countries.

#### 2025-04-24

- Release Notes for version [57.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/57.0.0).

#### 2025-04-17

- Release Notes for version [56.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/56.0.0).
- Release Notes for version [56.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/56.1.0).

#### 2025-04-03

- Release Notes for version [55.3.0](https://github.com/oss-review-toolkit/ort/releases/tag/55.3.0).
- [ORT Community Day 2025](https://http://cd.oss-review-toolkit.org/) retrospective?

#### 2025-04-03

- Release Notes for version [55.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/55.2.0).
- [ORT Community Day 2025](https://http://cd.oss-review-toolkit.org/) and [OpenChain & Friends](https://openchainproject.org/news/2025/02/20/openchain-and-friends-stuttgart) schedule has been finalized. (@tsteenbe)

#### 2025-03-27

- Release Notes for version [55.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/55.1.0).

#### 2025-03-20

- Release Notes for version [55.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/55.0.0).

#### 2025-03-13

- Release Notes for version [54.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/54.0.0).
- Contributors should not get distracted by the code coverage checks
  - They are optional anyway
  - And inaccurate currently due to Kotlin-specific (generated code etc.)
    - Maybe switch from JaCoCo to https://github.com/Kotlin/kotlinx-kover at some point?
- Review requested for https://github.com/oss-review-toolkit/ort/pull/9872.
- Parts of the community did meet at [FOSS Backstage](https://25.foss-backstage.de/).

#### 2025-03-06

- Release Notes for version [53.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/53.0.0).
- [ORT Community Day 2025](https://github.com/oss-review-toolkit/ort/wiki/ORT-Community-Day-2025) April 9th in Ludwigsburg, part of larger [OpenChain & Friends](https://openchainproject.org/news/2025/02/20/openchain-and-friends-stuttgart) event. (@tsteenbe)

#### 2025-02-27

- Release Notes for version [52.0.1](https://github.com/oss-review-toolkit/ort/releases/tag/52.0.1).
- Release Notes for version [52.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/52.1.0).
- Providing access to / hosting a Black Duck instance for CI tests, development and maintenance.

#### 2025-02-20

- Release Notes for version [52.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/52.0.0).
- User who have configured ScanCode's `commandLine` / `commandLineNonConfig` in `config.yml` need to replace spaces with commas:
  - I.e. `commandLine: '--copyright --license --info --strip-root --timeout 300'` should become `commandLine: '--copyright,--license,--info,--strip-root,--timeout,300'`.
  - The scan storage lookup is not affected by this change.

#### 2025-02-13

- Release Notes for version [51.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/51.0.0).
- Release Notes for version [51.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/51.1.0).

#### 2025-02-06

- Release Notes for version [50.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/50.0.0).
  - Includes several fixes of the WebApp reported and restyling of severity icons in rule violations and issues tables
- Updates from FOSDEM:
  - Martin von Willebrand,  Nikola Babadzhanov and @tsteenbe presented ORT, DoubleOpen and ORT server at [licensing and security workshop](https://workshop.aboutcode.org/) prior to FOSDEM.
  - Potentially interesting FOSDEM tracks (sessions were recorded)
    - [SBOM devroom](https://fosdem.org/2025/schedule/track/sbom/)
    - [Legal and Policy](https://fosdem.org/2025/schedule/track/legal-and-policy/)
  - Zendis: ORT is now part of OpenCode.de's Badge Program. @tsteenbe in touch with Zendis
  - ORT Community Days at OpenChain & Friends event (April 7-9) see also this [pitch deck](https://1drv.ms/p/s!AmKXo-n99fQEozY_nDzeIPM_0w6l?e=sjXyGz)
    - How should one tackle/approach to snippets within one's codebase (for AI, licensing, security)? When should snippet scanning best be done, at which stage in the development/delivery?
    - Use CVSS v4 for vulnerabilities, does it make sense to make comparison. Should ORT do vulnerability management too or not? Vulnerability curations as version ranges maybe, or severity scores wrong or you lower the risk based on your context?
- Upcoming: @tsteenbe besides working on the WebApp reporter is working on refactoring/restyling of the ORT project website. Looking for contributors/testers/devs.
- @hanna-modica reported that SPDXDocumentFile is broken due to a [PR 9680](https://github.com/oss-review-toolkit/ort/pull/9680)- @mnonnenmacher will look into it and possible talk to @sschuberth next week.

#### 2025-01-30

- Release Notes for version [48.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/48.0.0).
- Release Notes for version [49.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/49.0.0).
- Maybe discuss about ["vendored" dependencies](https://github.com/oss-review-toolkit/ort/pull/9864#discussion_r1935186260)?

#### 2025-01-23

- Release Notes for version [47.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/47.0.0).
- [Web-App refactoring PR](https://github.com/oss-review-toolkit/ort/pull/9804) looking for TypeScript / React devs for review.
- Bazel support should not be marked as "experimental" anymore
  - Ensure Bazel 8 support
- Concerns about several regressions after the Node package manager refactorings:
  - The issue with [truncated PNPM output](https://github.com/pnpm/pnpm/issues/7378) is [still a problem](https://github.com/oss-review-toolkit/ort/issues/9405#issuecomment-2609353719).
  - Some [nested PNPM projects cannot be analyzed anymore](https://github.com/oss-review-toolkit/ort/pull/9771).
  - [Problems with references to NPM prject dependencies](https://github.com/oss-review-toolkit/ort/issues/9699) that cause the `DependencyGraphBuilder` to fail.

#### 2025-01-16

- Release Notes for version [46.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/46.0.0).
- Ongoing effort to make Black Duck provide us with access to an instance for testing.
- Question about status of Docker image scans:
  - [Tern](https://github.com/tern-tools/tern) is dead.
- Reinforcing the idea to not only rewrite SPDX "import" (currently the `SpdxDocumentFile` analyzer) based on the official SPDX Java library, but also to support CycloneDX import (similar to like GitLab does now for license management).

#### 2025-01-09 (first meeting in 2025)

- Release Notes for version [45.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/45.0.0).
- Asking Porsche to test the new Black Duck advisor.
- Sharing plans for having ORT Community Days 2025 some time in April in the Stuttgart area, teaming up with other events.

#### 2024-12-19 (last meeting in 2024)

- Release Notes for version [44.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/44.0.0).
- Clarified a misunderstanding in the review of https://github.com/oss-review-toolkit/ort/pull/9487, which does not actually seem to modify the serialization.
- Agreed to move forward with https://github.com/oss-review-toolkit/ort/issues/8485 my cherry-picking the commits from @daniel-kr to a PR for further discussion.
- Clarified that there's still https://github.com/oss-review-toolkit/ort/issues/4519 and the intention to solve it. The first step would probably still be to just [conclude copyright holders](https://github.com/oss-review-toolkit/ort/pull/5680), not full CRUD operations to start with.

#### 2024-12-12

- Release Notes for version [43.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/43.0.0).
- Release Notes for version [43.0.1](https://github.com/oss-review-toolkit/ort/releases/tag/43.0.1).
- Deadline for [SBOM Plugfest](https://resources.sei.cmu.edu/news-events/events/sbom/participate.cfm) was extended until the end of the week.

#### 2024-12-05

- Release Notes for version [42.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/42.1.0).
- [ORT Server](https://eclipse-apoapsis.github.io/ort-server/) demo.

#### 2024-11-28

- Release Notes for version [42.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/42.0.0) (DON'T PANIC 😱).
- Discussions about:
  - [Including unlicensed files in scanner results / SPDX reports](https://github.com/oss-review-toolkit/ort/issues/9435).
    - The next step would be top allow package configurations / license fidning curations to crate such `NONE` findings to "something" in order to ensure that each file of an unmanaged project has some license information attached.
  - [Populate SPDX's `licenseInfoFromFiles` also for the scanned project itself](https://github.com/oss-review-toolkit/ort/issues/8485).
    - Probably a rather straight-forward change [somewhere over here](https://github.com/oss-review-toolkit/ort/blob/dcc41dfcbebb1802253cf93d4c198981a9a5746a/plugins/reporters/spdx/src/main/kotlin/SpdxDocumentModelMapper.kt#L67-L71).
- ORT to participate in the [SBOM Harmonization Plugfest 2024](https://resources.sei.cmu.edu/news-events/events/sbom/participate.cfm)?
  - At least https://github.com/oss-review-toolkit/ort/issues/7449 would be a blocker.
  - Plans to add all mentioned test repos to an ORT server instance for "public viewing".

#### 2024-11-21

- Release Notes for version [41.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/41.0.0).

#### 2024-11-14

- Release Notes for version [40.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/40.0.0).
- Update of WebApp report coming soon (@tsteenbe). Looking for testers.

#### 2024-11-07

- Release Notes for version [39.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/39.0.0).
  - Note that third-party plugins now *need* to be copied into the `plugin` directory; previously they were tolerated in the `lib` directory of an ORT installation as well.
- Remove PR labels for breaking changes as we have them in release notes, and having both [causes confusion](https://github.com/oss-review-toolkit/ort/issues/9342#issuecomment-2449697634).
  - No objections to remove breaking change related labels in favor of documenting breaking changes in [conventional commit `BREAKING CHANGE:` footers](https://www.conventionalcommits.org/en/v1.0.0/#summary) and showing them in the release notes.
- Add a "Project" suffix to IDs of projects (like "MavenProject") to solve the specific problem of project vs package ID duplicates.
  - No additional concerns, proceed with the implementation.

#### 2024-10-31

- Release Notes for version [38.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/38.0.0) (Halloween edition 🎃)
- Discussions about how to read in invalid SPDX produced by Snyk (Copyright text is explicitly set to empty)
  - Also see the somewhat related https://github.com/oss-review-toolkit/ort/issues/8052 to decouple parsing from validation.
  - Other ideas include to have a separate SPDX ➡️ ORT Result helper command to uses the new SPDX library.
  - As a general remark, if packages need to be manually declared, the [package list file](https://github.com/oss-review-toolkit/ort/blob/01340ed602fae6742e404b4b888ae218b61dab78/helper-cli/src/main/kotlin/commands/CreateAnalyzerResultFromPackageListCommand.kt#L61-L63) should be preferred over creating SPDX files for the [SpdxDocumentFile](https://github.com/oss-review-toolkit/ort/blob/01340ed602fae6742e404b4b888ae218b61dab78/plugins/package-managers/spdx/src/main/kotlin/SpdxDocumentFile.kt#L254-L258) analyzer.

#### 2024-10-24

- Release Notes for version [37.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/37.0.0).
- Breaking configuration changes for [plugins](https://github.com/oss-review-toolkit/ort/pull/9325/commits/6622f9fecaeaec411787509a04b57a21dc7fcb2e) and [license file patterns](https://github.com/oss-review-toolkit/ort/pull/9325/commits/d29730939d941bddc15f9e18250a2be62721b0b7).
- Sharing the [larger discussion about package namespaces](https://github.com/package-url/purl-spec/pull/176) in ORT vs. purl and their encoding, e.g. [ORT IDs do not contain namespaces for Go packages](https://github.com/oss-review-toolkit/ort/blob/d169faef5df824f2139c1bfc0608d855b6b9b5b7/plugins/package-managers/go/src/main/kotlin/GoMod.kt#L283-L296), but [purl does](https://github.com/package-url/purl-spec/blob/fa4881f3beab3a8748680690c57846fdd75091cd/test-suite-data.json#L26-L37), which [has an impact on encoding](https://github.com/oss-review-toolkit/ort/issues/9298).

#### 2024-10-17

- Release Notes for version [36.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/36.0.0).
- Further [discussion](https://github.com/oss-review-toolkit/ort/discussions/9290) of how to handle Bazel monorepos where a singl emodule file refers to all projects in the monorepo, but only a subset of that should be analyzed.
  - One idea is a package-manager-specific option for Bazel to filter projects parsed from the module file before analyzing them. 

#### 2024-10-10

- Release Notes for version [34.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/34.0.0).
- Release Notes for version [35.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/35.0.0).
- First [Release Candidate](https://github.com/eclipse-apoapsis/ort-server/releases/tag/0.1.0-RC1) for the ORT Server.
- Discussion about different root causes for duplicate identifiers
  - The same "thing" could be seen as both a dependency and a project in a (mono-)repo that has project A with dependency package B, but the source code of B is hosted in the same repo.
  - E.g. NPM and Yarn projects could depend on the same (?) package, but it gets pulled from different (private) registries.
  - ORT's logic to come up with project names for projects without (enough) metadata (like Python's `requirements.txt` files) could create name / id clashes.
  - See https://github.com/oss-review-toolkit/ort/issues/9417.
- Alliander has published their [OSPO Code Scanner](https://github.com/alliander-opensource/ospo-code-scanner) and ORT is part of it 😃 

#### 2024-10-03

- No weekly call on October 3rd as it a national holiday in Germany so most people will have a day off. Next call will be October 10th. Althought there will not be a call the ORT project will have a release this week as usual.
- Release Notes for version [34.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/34.0.0) (will be discussed on [2024-10-10](#2024-10-10)).

#### 2024-09-26

- Release Notes for version [33.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/33.1.0).
- Any objections to [move to Java 21](https://github.com/oss-review-toolkit/ort/pull/9134)?
  - No objections let's be bold and remove it to see if something breaks.
  - But first add the `javaVersion` feature to "legacy" Gradle analyzer.
- Any objections to [remove the Nexus IQ advisor](https://github.com/oss-review-toolkit/ort/pull/9109)?
  - No objections, no one seems to be using it still.

#### 2024-09-19

- Release Notes for version [33.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/33.0.0).
- Improved vulnerability data model maintains CVSS vectors; need to change vulnerabilits rules as shown [here](https://github.com/oss-review-toolkit/ort-config/pull/240).
- `python-inspector` support broken with `setuptools` 75.0.0, see https://github.com/aboutcode-org/python-inspector/issues/190.

#### 2024-09-12

- Release Notes for version [32.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/32.0.0).

#### 2024-09-05

- Release Notes for version [31.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/31.0.0).
- @mnonnenmacher to talk about the new plugin API.
- Welcome @nnobelis as a new commiter to the ORT project!
- Reto continues to work on and off on Conan 2 support
  - Can we limit ourselves to only support lockfiles?
- Enrico introduces himself
  - Looks forward to the Black Duck integration issues beig worked on
  - Has problems making ORT take custom configuration into use
    - Maybe related to https://github.com/oss-review-toolkit/ort-ci-github-action/issues/35?
- We need to properoly maintain the (or a new version of) GitHub action.

#### 2024-08-29

- Release Notes for version [30.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/30.0.0).
- Should [Curations, Package Configurations and Concluded licenses also apply to modified packages](https://github.com/oss-review-toolkit/ort/pull/9028#discussion_r1730944685)?
- [Setting author information for all SBOM reporters](https://github.com/oss-review-toolkit/ort/issues/9017)

#### 2024-08-22

- Release Notes for version [29.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/29.0.0).
  - No more vulnerabilities, thanks to the removal of the GitHub defects advisor.
- Release Notes for version [29.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/29.1.0).
- Handing multiple SCANOSS line ranges for snippets.
- Heads up: AOSD 2.0 will get an update to 2.1 soon.
- Discussion about vulnerabilities reported for ORT Docker images; the majority probably comes from the base image.

#### 2024-08-15 (first meeting after summer break)

- Release Notes for version [28.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/28.0.0).
  - Sonatype report [has 1 vulnerability](https://sbom.sonatype.com/report/T1-a4e79c5353879ed9b588-8d12be82800de-1723707091-434d4c0498ee4bdfbe2114742618465e) for an outdated Ktor version.
  - Comes from Expedia's `graphql-kotlin-ktor-client` for which we're [stuck on a old version](https://github.com/oss-review-toolkit/ort/pull/7539).
  - Maybe migrate to https://github.com/apollographql/apollo-kotlin?
  - Agreement to simply remove the GitHub defects advisor, see https://github.com/oss-review-toolkit/ort/pull/8994.

#### 2024-07-18 (last meeting before summer break)

- ~No release due to Sonatype issues.~ *Edit:* The issue was fixed shortly after the meeting.
- Release Notes for version [27.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/27.0.0).

#### 2024-07-11

- Release Notes for version [26.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/26.0.0).
- @tsteenbe announces to show curations as part of the web app
  - Needs help with evaluated model changes
  - Related issues:
    - https://github.com/oss-review-toolkit/ort/issues/1894
    - https://github.com/oss-review-toolkit/ort/issues/2959
- Proposal to kill processes after some amount of time / receiving no stdout / stderr output
  - Also see https://github.com/oss-review-toolkit/ort/issues/4668
- Idea about conventional exceptions that could be thrown to not continue scanning / analysis of remaining packages

#### 2024-07-04

- Release Notes for version [25.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/25.1.0).
- Is someone willing to work on [adding an expiration date to resolutions](https://github.com/oss-review-toolkit/ort/issues/5204)?
- @heliocastro is willing to contribute a [Markdown reporter](https://github.com/oss-review-toolkit/ort/issues/6538) for vulnerabilities for use in GitHub action job summaries.
- Porsche is eager to get SPDX 2.3 (and 3.0 support), see https://github.com/oss-review-toolkit/ort/issues/5445.

#### 2024-06-27

- Release Notes for version [25.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/25.0.0).
- Use-cases for "non-repository" input to the analyzer
- Accouncement of `orthw` for Python as a separate project; will eventually deprecate https://github.com/oss-review-toolkit/orthw.

#### 2024-06-20

- Release Notes for version [24.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/24.0.0).
- Sneak peek at the ORT Server frontend UI hosted at Double Open / Scaleway.

#### 2024-06-13

- Release Notes for version [22.8.0](https://github.com/oss-review-toolkit/ort/releases/tag/22.8.0).
- Release Notes for version [23.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/23.0.0).
- Any objections to raise the min. supported Conan version to 1.44.0? See https://github.com/oss-review-toolkit/ort/pull/8759.
  - No concerns were raised during the community meeting.
- Integrating Black Duck as advisor (https://github.com/oss-review-toolkit/ort/issues/8739)
  - Frank is planning to work on the topic and currently collecting more information.
  - Porsche has a working solution which is currently internal and might be contributed in the future.
  - Frank will schedule a meeting with the interested parties to discuss the technical details.

#### 2024-06-06

- Release Notes for version [22.7.0](https://github.com/oss-review-toolkit/ort/releases/tag/22.7.0).
- Move `NestedProvenance` to model: https://github.com/oss-review-toolkit/ort/pull/8724
- Proposal to refactor [CVSS enums](https://github.com/oss-review-toolkit/ort/tree/main/model/src/main/kotlin/vulnerabilities) to a sealed class to solve https://github.com/oss-review-toolkit/ort-config/pull/193/files#r1625429429.

#### 2024-05-30

- Release Notes for version [22.6.0](https://github.com/oss-review-toolkit/ort/releases/tag/22.6.0).
- Ok to remove JitPack builds?
  - No objection, but probably ask again next week with more participants.

#### 2024-05-23

- Release Notes for version [22.4.0](https://github.com/oss-review-toolkit/ort/releases/tag/22.4.0).
- Release Notes for version [22.5.0](https://github.com/oss-review-toolkit/ort/releases/tag/22.5.0).
- [Issue](https://github.com/oss-review-toolkit/ort/issues/8663) with `scancode` missing from the Docker image since [22.3.0](https://github.com/oss-review-toolkit/ort/releases/tag/22.3.0) is gone with release 22.5.0.

#### 2024-05-16

- Release Notes for version [22.3.0](https://github.com/oss-review-toolkit/ort/releases/tag/22.3.0).
- [CycloneDX 1.6 support](https://github.com/oss-review-toolkit/ort/issues/8505) delayed due to bugs in their core library.
  - Probably stick with writing out CycloneDX 1.5 by default until more tools support 1.6 features.

#### 2024-05-09 (skipped)

Skipped due to a public holiday in Germany and elsewhere.

#### 2024-05-02

- Release Notes for version [22.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/22.2.0).
- Backlog grooming of issues was made on 2024-04-29 by @sschuberth @tsteenbe @mnonnenmacher and @fviernau - closed tickets with sentence "Closed as part of backlog grooming. Feel free to comment if you would like to contribute to this."
- Discussion about how to display effective licenses in the web-app report
  - Community favorite is to consolidate declared, detected and effective license information in a combined "Licensing" tab
  - Details about how to summarize licensing information (summary header vs. licensing tab) still need to be figured out
  - Generally tabs should not be reordered automatically or hidden if there is no content, but the first tab to act upon in a usual workflow should be made active by default

#### 2024-04-25

- Release Notes for version [22.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/22.1.0).

#### 2024-04-18

- Release Notes for version [22.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/22.0.0).
- SPDX [3.0](https://github.com/spdx/spdx-spec/releases/tag/v3.0) is [there](https://github.com/spdx/spdx-3-model/releases/tag/3.0): https://spdx.github.io/spdx-spec/v3.0/annexes/diffs-from-previous-editions/
  - Upstream Java library [does not support it yet](https://github.com/spdx/Spdx-Java-Library/issues/178).
- Idea to fix https://github.com/oss-review-toolkit/ort/issues/8462 by extending the custom deserializer for the `data` field.
- @fviernau asks for poll about Static HTML layout changes.
  - Probably first a brainstorming session by voice.

#### 2024-04-11

- Release Notes for version [21.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/21.0.0).
- Discussion on solution on improving copyright holders within ORT
  - Anton from VW showed table with examples, see slide 15 in https://github.com/oss-review-toolkit/ort/files/14692577/ORT-at-Volkswagen.pdf.
  - Is post-processing done by ScanCode an intentionally feature or unwanted side-effect
    - Philippe: Not unwanted side affect, no dependency on third party libs that introduces the issues - it's a design decision from ScanCode to harmonize 
    - Martin: What about just getting the original copyrights directly from ScanCode? But that boils down - does someone have resources to work on this?
    - Philippe: Can't out of the top of my head say effort required. Could set up project on OpenCollective to pull funding.
    - Rishi: Think it worth to do some research and put a price / effort required to fix this so ORT users can bring this back to their 
 organizations.
    - Thomas propose to set up a group of folks:
       - Users: clear description of all issue, provide test data and willingness support testing any solution or raise resulting document within their organizations
       - Scancode: Willingness to do initial research to determine parts of the code impacted, possible solutions and coach devs on how to fix issues
       - Both sides: Estimate effort required
       - Agreement to work on this
       - Anton: happy to provide test data and solution statement, create issue on ScanCode
       - Philippe: Happy to support
       - Rishi: To provide test data support, feedback on problem statement
       - Thomas: Will take coordination from ORT TSC
 - Possible solution:
    - ORT users such as VW provide raw copyrights issues or results from internal research to the ScanCode project so they become aware of issues. More issues/ edge cases reported will in better solution
    - ScanCode to [add option to include unprocessed copyrights](https://github.com/nexB/scancode-toolkit/issues/3743) in the scan results
    - Implement copyright curations within ORT that enable curations based on processed and unprocessed copyrights
    - Fix things upstream in ScanCode, @pombredanne says it possible but lack resources to work on it - he open to contributions/funding
    - Include unprocessed copyrights from ScanCode into the ORT result optionally
      - @mnonnemacher: Would like to see the format coming from ScanCode before inclusion, let discuss this further
  -  Philippe reports they are working on copyrights to make it faster so more input they receive it the better they can make it.

#### 2024-04-04

- Release Notes for version [20.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/20.1.0).
- Interest in post-processing of copyright holders to work around [ScanCode](https://github.com/nexB/scancode-toolkit/issues/1566) [issues](https://github.com/nexB/scancode-toolkit/issues/3635)? (@vw-anton)
- Currently [stuck with Cargo < 1.77](https://github.com/oss-review-toolkit/ort/issues/8480).
- Discussion about [removing support for the deprecated `dep` tool](https://github.com/oss-review-toolkit/ort/issues/8443#issuecomment-2036563944).
- Heads up about an [old SVN issue that reappeared](https://github.com/oss-review-toolkit/ort/issues/5232#issuecomment-2036427384).

#### 2024-03-28

- Release Notes for version [20.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/20.0.0).
- ORT Community Days - slides have been added to [schedule](https://github.com/oss-review-toolkit/ort/wiki/ORT-Community-Days-2024#schedule) (@tsteenbe)
- ScanCode 32.1.0 was released, [planning to upgrade](https://github.com/oss-review-toolkit/ort/issues/8457)
  - Will allow to solve https://github.com/oss-review-toolkit/ort/issues/8190.

#### 2024-03-21

- Release Notes for version [19.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/19.0.0).
- Release Notes for version [19.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/19.1.0).
- Discussion about introducing a `--packages-depth` parameter to the scanner, for the summary see: https://github.com/oss-review-toolkit/ort/pull/8372#issuecomment-2011774967

#### 2024-03-14

- Release Notes for version [18.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/18.0.0).

#### 2024-03-07 (ORT Community Days Edition)

- Release Notes for version [17.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/17.1.0).

#### 2024-02-29

- Release Notes for version [17.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/17.0.0).

#### 2024-02-22

- Release Notes for version [16.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/16.0.0).
- ORT Community Days - prelimairy schedule available. (@tsteenbe)
- Discussions about
  - "Quick" analyzer that might only work when lockfiles are already present, or only produce a flat list of dependencies (maybe [involving deps.dev](https://github.com/oss-review-toolkit/ort/issues/4112)).
    - See https://github.com/oss-review-toolkit/ort/issues/8361.
  - Need to advise about [outdated dependencies](https://github.com/oss-review-toolkit/ort/issues/4903) (or at least have the [publishing date](https://github.com/oss-review-toolkit/ort/issues/4952)) and [health metrics](https://github.com/oss-review-toolkit/ort/issues/3317) in general.
  - A new host for the weekly meetings.

#### 2024-02-15

- Release Notes for version [15.3.0](https://github.com/oss-review-toolkit/ort/releases/tag/15.3.0).
- Discussion about https://github.com/oss-review-toolkit/ort/issues/8249.

#### 2024-02-08

- Release Notes for version [15.2.0](https://github.com/oss-review-toolkit/ort/releases/tag/15.2.0).
- Discussion about current Docker image build issues (exceeding storage limits; probably arm64 related).

#### 2024-02-01

- Release Notes for version [15.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/15.0.0).
- What to do about broken Git sparse checkouts? (https://github.com/oss-review-toolkit/ort/issues/8195, @mnonnenmacher)

#### 2024-01-25

- Release Notes for version [14.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/14.0.0).
- Discuss https://github.com/oss-review-toolkit/ort/issues/8052.
  - Community feedback is for a reporter-specific option.
- Discuss https://github.com/oss-review-toolkit/ort/issues/7186.
  - Community feedback is for simplifying the `given` term to semantically equivalent terms.

#### 2024-01-18

- Release Notes for version [13.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/13.0.0).
- [ORT Community Days 2024](http://cd.oss-review-toolkit.org/): Registration and Call for Speakers is open. Seats are limited so [reserve yours](https://docs.google.com/forms/d/e/1FAIpQLSdocCKnElEJBo9dROFXmDFCwZnOd74tUGyMJT2lH_whdItqww/viewform?usp=sharing) asap - if would like to speak submit your talk via this [form](https://docs.google.com/forms/d/e/1FAIpQLSeXipuL-osXg8MqRLEZtkVlKEJ4sQVI4oe1bGLNcrYnw1-AVA/viewform?usp=sf_link).

#### 2024-01-11

First weekly meeting in 2024, happy new year! 

- Release Notes for version [12.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/12.0.0).
- Pointing out the discussion about ScanCode "tampering" with [Copyright symbols](https://github.com/nexB/scancode-toolkit/issues/3635) and [Umlauts](https://github.com/nexB/scancode-toolkit/issues/1566#issuecomment-1284208989).
- The "ORT Server" has been announced as part of the [Eclipse Overlay](https://projects.eclipse.org/proposals/eclipse-overlay) project proposal.
- Update on [ORT Community Days 2024](http://cd.oss-review-toolkit.org/) (@tsteenbe)

#### 2023-12-21

- Release Notes for version [11.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/11.0.0).
- @vw-anton asks about how security vulnerabilitzies in ORT are handled, as he seen some to be reported in this tooling.
  - We don't see anything being reported at
    - https://github.com/oss-review-toolkit/ort/security
    - https://sbom.sonatype.com/report/T1-118f0f57da8c6b3097cc-8d12be82800de-1703147258-6b9b8aa4b9fe4953ac61f68ba32c4c1e
  - @vw-anton will share the details where his findings come from.

#### 2023-12-14

- Release Notes for version [10.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/10.0.0).

#### 2023-12-07

- Release Notes for version [9.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/9.0.0).
- Please migrate from `--skip-excluded` CLI options to `-P ort.<tool>.skipExcluded=true` CLI options for the respective `<tool>` or configuration options in `config.yml`.
- There is a performance problem with the "DefaultDir" package curation provider with file systems mounted over NFS as it walks *all* files. Ideas are:
  - Create an option for the provider to assume an `ort-config`-like layout which allows for a direct lookup.
  - Create a new provider which does the same thing.
  - Create an option for the "OrtConfig" provider to read from a directory instead of Git repository.
- Discussion about whether path excludes should ignore scan timeout errors only for packages or also projects.
  - Probably limit this feature to packages. For project still an issue resolution would be the way tro go.

#### 2023-11-30

- Release Notes for version [8.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/8.0.0).
  - Again hiccups in publishing artifacts to Maven Central, will republish later today.
- @tsteenbe [working on WebApp updates](https://github.com/oss-review-toolkit/ort/pull/7952) (replacing [PR #6552](https://github.com/oss-review-toolkit/ort/pull/6552) and [PR #6589](https://github.com/oss-review-toolkit/ort/pull/6598)).

#### 2023-11-23

- Release Notes for version [7.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/7.1.0).
  - Hiccup in publishing artifacts to Maven Central, will republish later today.
- Discuss [reasons to use / keep the static HTML report](https://github.com/oss-review-toolkit/ort/pull/7916#issuecomment-1822405977).
  - Helio: Still in use, uses less memory than *generating* the web app report for large projects.
  - Frank: Static HTML is faster to generate, source code link feature still unique, searching through the whole content is easier as not things need to expand with the mouse.
  - Jens: Faster to get / search the necessary information.
- No objection to make `ReportTableModel` non-public.
- Does the Maven package manager support Eclipse p2 repositories based on [Tycho](https://tycho.eclipseprojects.io/doc/latest/)? (@oheger-bosch)
  - Currently no OSGi support (maybe also [BndTool](https://github.com/oss-review-toolkit/ort/issues/623) is related); looking at [old SW360 Antenna code](https://github.com/eclipse-archived/antenna/issues/55) could be a good starting point.
- Investigate Slack Huddles for future community meetings to give attendees access to text chat, and probably attract more people to join our Slack workspace in general.

#### 2023-11-16

- Release Notes for version [7.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/7.0.0).
- Reminder: The `latest` tag for Docker images points to the image build from the most recent Git version tag, while the `snapshot` Docker tag points to the most recent image built from `main`.

#### 2023-11-09

- Release Notes for version [6.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/6.1.0).
  - Will make a [6.1.1](https://github.com/oss-review-toolkit/ort/releases/tag/6.1.1) patch release today with a fix for bundling advisor plugins into the distribution.
- ORT was ubiquitous at [Mercedes-Benz FOSS Convention](https://opensource.mercedes-benz.com/convention/): Bosch, EPAM, Cariad, Mercedes-Benz, Porsche, ...
- Split https://github.com/oss-review-toolkit/ort/pull/7801 into more commits for a cleaner history.
  - After the merge, old Docker images will be cleaned up.

#### 2023-11-02

- Release Notes for versions [5.1.0](https://github.com/oss-review-toolkit/ort/releases/tag/5.1.0) and [6.0.0](https://github.com/oss-review-toolkit/ort/releases/tag/6.0.0).
- Creation of new ORT subdomain for Slack http://slack.oss-review-toolkit.org. Issue is that invite link is expired although it shouldn't, instead of updating the invite link into multiple places proposal is to include subdomain everywhere so we only have to update the link in one place. Also subdomain is easier to communicate (@tsteenbe)
- Epic created to improve ORT's docs https://github.com/oss-review-toolkit/ort/issues/7793. Looking for contributors. (@tsteenbe)


#### 2023-10-26 (skipped)

- General unavailability of participants (vacation, conferences).

#### 2023-10-19

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-10-12..2023-10-18+label%3A"release+notes").

#### 2023-10-12

- [Release Notes](https://github.com/oss-review-toolkit/ort/releases/tag/4.0.0).
- Discussion about recent major version bumps and how to avoid breaking changes
  - Split out code that is not core to ORT and version it independently (clients)
  - Make more code internal so that API changes are not public / breaking
  - Better document the area of breakage (API, configuration, etc.) similar to like we had for PRs
- Continue with [moving the docs and tutorial directories to the root](https://github.com/oss-review-toolkit/ort/pull/7518)?
  - @mnonnemacher and @tsteenbe will catch up with each other.
- People who want to help with organizing the [ORT Community Day(s) 2024](https://github.com/oss-review-toolkit/ort/wiki/ORT-Community-Day(s)-2024), reach out to @tsteenbe.

#### 2023-10-05

- [Release Notes](https://github.com/oss-review-toolkit/ort/releases/tag/3.0.0).
- Talk from @vw-anton about Volkswagen's current and future use of ORT.

#### 2023-09-28

- [Release Notes](https://github.com/oss-review-toolkit/ort/releases/tag/2.0.0).
- ORT Docker images [published](https://github.com/orgs/oss-review-toolkit/packages). Align on next steps.
- Update from @vw-anton about the ORT talk. -> Next week, 🎉!
- [ORT Community Day(s) planned](https://github.com/oss-review-toolkit/ort/wiki/ORT-Community-Day(s)-2024) for 6th & 7th of March 2024 at Bosch.IO Campus in Berlin-Tempelhof (FOSS Backstage is 4th & 5th of March 2024)

#### 2023-09-21

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-09-14..2023-09-20+label%3A"release+notes").
- Sneak peek for new [auto-generated release notes](https://github.com/sschuberth/ort/releases/tag/untagged-4f4a6bb2a766a1b54bf3).
  - How should release notes be presented going forward?
    - Focus on Breaking Changes, Bug fixes and Features; skip the rest
  - When should weekly releases be tagged?
    - Let's start with tagging on Thursdays before the Community Meeting
- Discussion about taking new features without also taking breaking changes
  - Mostly a resource issue, we'd need something like a "Release Manager" position; maybe funding from the ORT community would be possible?
- Host docs directly at https://oss-review-toolkit.org/ instead of https://oss-review-toolkit.org/ort/?
  - Maybe simply let https://oss-review-toolkit.org/ forward to https://oss-review-toolkit.org/ort/?
  - Is https://docs.oss-review-toolkit.org/ also an option?
- Move more (currently duplicate) parts out of the main `README.md` to the docs site
  - @mnonnenmacher will prepare a PR
- Have a look at @fviernau's PR: https://github.com/oss-review-toolkit/ort/pull/7488
- Brainstorming how to deal with generic-LicenseRef findings from ScanCode that do not have a concrete license text associated
  - Probably filter those out from reports via license classifications

#### 2023-09-14

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-09-07..2023-09-13+label%3A"release+notes").
- Need to re-tag version 1.0.0 due to bugs in the release process.
  - No objections / concerns from the community to "move" the [remote 1.0.0 tag](https://github.com/oss-review-toolkit/ort/releases/tag/1.0.0).
  - Tag 1.0.0 now points at [84600f33c8a713587236d48a935dad4cc642f42e](https://github.com/oss-review-toolkit/ort/commit/84600f33c8a713587236d48a935dad4cc642f42e).
- Present updated documentation website based on https://github.com/oss-review-toolkit/ort/pull/6705.

#### 2023-09-07

- Version 1.0.0 was tagged, points at [9d022a47b87c74b95021722b3d812c31f621d9e7](https://github.com/oss-review-toolkit/ort/commit/9d022a47b87c74b95021722b3d812c31f621d9e7).
  - No artifacts published yet, will be done.
  - ~Tag new version 1.1.0 today~ Postponed, see notes of next meeting.
- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-08-31..2023-09-06+label%3A"release+notes").
- New teams within oss-review-toolkit have been set up - we now have contributors, committers and technical steering committee teams who respectively have read, write and admin rights. Set up aligned with [ORT's Charter](https://github.com/oss-review-toolkit/ort-governance/blob/main/CHARTER.md), simplifies permissions and should enable any community member to show they are part of ORT community on their GitHub profile. (@tsteenbe)
- Clarify rules for curations and package configurations https://github.com/oss-review-toolkit/ort-config/issues/132. (@tsteenbe)
- @heliocastro reports about progress on https://github.com/oss-review-toolkit/ort/pull/7447.

#### 2023-08-31

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-08-24..2023-08-30+label%3A"release+notes").
- Plans to soon-ish tag version 1.0.0 of ORT and have weekly releases to Maven Central from then on.
  - There's demand to keep the JitPack releases.
  - JARs go to Maven Central (no wrapper shell scripts there).
  - Distribution archive (incl. wrapper shell scripts) should get attached to GitHub releases.
  - Any Docker image would get published to the GitHub container registry.
- The community should have a look at https://github.com/oss-review-toolkit/ort-config/issues/132 and chime in on upcoming rules.
- Initial discussion about how to improve performance for applying license choices.

#### 2023-08-24

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-08-17..2023-08-23+label%3A"release+notes").
- ORT is now [listed](https://github.com/interlynk-io/sbombenchmark.dev/issues/11) at https://sbombenchmark.dev/
  - Working on improving the [sbomqs](https://github.com/interlynk-io/sbomqs) score
    - https://github.com/oss-review-toolkit/ort/pull/7405
    - https://github.com/oss-review-toolkit/ort/pull/7410
- Following an [Slack conversation](https://ort-talk.slack.com/archives/C9NNJ54B1/p1690881364616719), a scanner option to take only existing scan result, but not actually perform a new scan was discussed; an issue will be created for this
  - See https://github.com/oss-review-toolkit/ort/issues/7434

#### 2023-08-17 (first meeting after summer break)

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-07-20..2023-08-16+label%3A"release+notes").
- ScanCode license exception pairs: https://github.com/oss-review-toolkit/ort/issues/7384
  - SPDX currently does not allow *any* custom exceptions for licenses; for SPDX 3, the [proposal](https://github.com/spdx/change-proposal/issues/4) is to introduce `AdditionRef-`
- ORT currently does not build due to a reincarantion of https://github.com/eclipse-sw360/sw360/issues/1259

#### 2023-07-20 (last meeting before summer break)

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-07-13..2023-07-19+label%3A"release+notes").
- Discussion about [versioning for releases](https://github.com/oss-review-toolkit/ort/issues/1901#issuecomment-1642058874)
  - Stick with plain SemVer for simplicity (remembering the date as part of a version if you want to upgrade is hard)
- Summer break after today's meeting
- Note about DNF / licnese choise performance issues, see [#6721](https://github.com/oss-review-toolkit/ort/pull/6721) and [#7316](https://github.com/oss-review-toolkit/ort/pull/7316)

#### 2023-07-13

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-07-06..2023-07-12+label%3A"release+notes").
- Quick update on [Publish the Docker image to a public repository](https://github.com/oss-review-toolkit/ort/issues/2441)
  - @heliocastro is working on it, expects progress this week
  - Scanning ORT with ORT is not part of the topic
- Presentation about [Double Open Server](https://github.com/doubleopen-project/dos) by @mmurto
  - Main goals are to scan and share results on the server side, plus a UI for curations (similar of [FOSSology](https://github.com/fossology/fossology))
  - [Fork of ORT](https://github.com/doubleopen-project/ort/tree/door) basically just constain a [client](https://github.com/doubleopen-project/ort/tree/door/clients/dos) plus [scanner plugin](https://github.com/doubleopen-project/ort/tree/door/plugins/scanners/dos) which could eventually be hosted separately
- Idea to list related projects similar to [adopters](https://github.com/oss-review-toolkit/ort/blob/main/ADOPTERS.md)
  - We already have [related tools](https://github.com/oss-review-toolkit/ort/blob/main/README.md#related-tools) in the README

#### 2023-07-06

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-06-29..2023-07-05+label%3A"release+notes").
- Are people still there next Thursday? -> @mmurto could give a presentation about dos(-ort).

#### 2023-06-29

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-06-22..2023-06-28+label%3A"release+notes").
- Anyone having [issues](https://github.com/oss-review-toolkit/ort/issues/7219) using `yq` on ORT result files?
  - No issues with parsing YAML; e.g. Porsche is using a custom reporter anyway to not rely on ORT's internal result file format :+1:

#### 2023-06-22

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-06-15..2023-06-21+label%3A"release+notes").
- Update on adding [Bosch](https://github.com/oss-review-toolkit/ort/issues/6701) and [CARIAD](https://github.com/oss-review-toolkit/ort/issues/6888) as adopters?
  - CARIAD: Mid-September
  - Bosch: PR will come soon
- Can @mmurto tell us something about the [Double Open Server](https://github.com/doubleopen-project/dos) (and the [ORT fork](https://github.com/doubleopen-project/dos-ort) for it)?
- Work ongoing to [support ScanCode 32.x.y](https://github.com/oss-review-toolkit/ort/issues/6617).
- Docker size / build time issues
  - https://github.com/oss-review-toolkit/ort/issues/3230
  - Idea: Install third-party CLI tools required e.g. by the analyzer dynamically at runtime of ORT in the Docker container.
    - Will be added to https://github.com/oss-review-toolkit/ort/pull/7112.
- Discussion about [always showing the issue tab](https://github.com/oss-review-toolkit/ort/pull/7171) in the web-app reporter
  - Please "vote" on the underlying [issue](https://github.com/oss-review-toolkit/ort/issues/6232) and [PR](https://github.com/oss-review-toolkit/ort/pull/7171), and comment e.g. on whether this needs to be hidden behind a feature flag / reporter-sopecific option etc.

#### 2023-06-15

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-06-08..2023-06-14+label%3A"release+notes").

#### 2023-06-08

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-06-01..2023-06-07+label%3A"release+notes").
- FYI: https://github.com/oss-review-toolkit/ort/pull/7104
- Bring up https://github.com/oss-review-toolkit/ort/issues/6980 again, which got stalled due to replies being perceived in the wrong way.

#### 2023-06-01

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-05-25..2023-05-31+label%3A"release+notes").

#### 2023-05-25

- [Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-05-11..2023-05-24+label%3A"release+notes").
- Enable the ORT config curation provider by default? (Also see [this comment](https://github.com/oss-review-toolkit/ort/pull/7013#issuecomment-1551443715).)
  - Ok, if ensured that no legally relevant properties are curated (e.g. no "concluded_license") / only "technical" curations are done.
  - Need to take care to disable the `OrtConfig` provider in places where [ort-config](https://github.com/oss-review-toolkit/ort-config) is cloned to the default location.
- Rewritten [GitLab job for ORT](https://github.com/oss-review-toolkit/ort-gitlab-ci) (@tsteenbe)
  - Will probably go to https://github.com/oss-review-toolkit/ort-ci-gitlab and flipped public
  - https://github.com/oss-review-toolkit/ort-gitlab-ci can then be archived
  - https://github.com/oss-review-toolkit/ort-ci-base can then be deleted
- Diff command for ORT result files (to compare end-to-end runs of ORT pipelines, e.g. for acceptance tests)
  - Agreed to be useful
  - No strong opinion whether it should be a main or helper-cli command

#### 2023-05-18 (skipped)

Public holiday in Germany.

#### 2023-05-11

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-05-04..2023-05-10+label%3A"release+notes").
- [WebApp report: wrong scope](https://github.com/oss-review-toolkit/ort/issues/6239)
- @maxhbr suffers from a side-effect of [NoticeTemplate reporter fails if no scanner archive storage is configured](https://github.com/oss-review-toolkit/ort/issues/3121) as reports are different on different machines depending on whether the license file archives are present or not
- Basic agreement that license file archives should become mandatory like file listings will be

#### 2023-05-04

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-04-27..2023-05-03+label%3A"release+notes").
- Merge [Update antd package](https://github.com/oss-review-toolkit/ort/pull/6552)?
  - @jens-erdmann and @tsteenbe will follow-up.
- Discussion about reoccurring use-cases for [Configurable URL replacements for the analyzer](https://github.com/oss-review-toolkit/ort/issues/6698).
  - Idea: Implement as a curation provider.

#### 2023-04-27

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-04-20..2023-04-26+label%3A"release+notes").
- [Support for .yaml file endings](https://github.com/oss-review-toolkit/ort/issues/6848)
  - General agreement to not support another file extension by default but add a warning in this case. Also, there is already the `--repository-configuration-file` option.
- [Parallelize python-inspector during analyzer execution](https://github.com/oss-review-toolkit/ort/issues/6206)
  - Closing in favor of upstream issue.
- [Resolution: Expiration Date](https://github.com/oss-review-toolkit/ort/issues/5204)
  - Agreed that the feature makes sense as a "frist class citizen" of resolutions, more use-cases discovered during the discussion.
- [Add `color` property to the categories in `license-classifications.yml`](https://github.com/oss-review-toolkit/ort/issues/4150)
  - Visual representation should stay separate from license semantics. Use the below idea of a custom CSS file for the web-app reporter instead.
- [Allow user to pass their own CSS file to the WebApp reporter](https://github.com/oss-review-toolkit/ort/issues/2643)
  - Keep the issue open for people who might be interested in e.g. coloring licenses based on classifications (see above).
- Drop CVS support?
  - Out of 350000 packages, 1 is hosted in CVS (at Bosch, who have configured ORT to try source artifact first).
  - Tag last version with CVS support and create a Q&A discussion entry about it, for people who might want to pick it up again (as a third-party plugin).
- [Add support for darcs VCS](https://github.com/oss-review-toolkit/ort/issues/675)
  - No follow-ups since the issue was filed in 2018 -> closing.
  - Similar to above, encourage people to write their own plugin if needed instead.
- [Add Raco (Racket) as supported package manager](https://github.com/oss-review-toolkit/ort/issues/1326)
  - No follow-ups since the issue was filed in 2019 -> closing.
- [Add shards (Crystal) as supported package manager](https://github.com/oss-review-toolkit/ort/issues/756)
  - No follow-ups since the issue was filed in 2018 -> closing.

#### 2023-04-20

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-04-13..2023-04-19+label%3A"release+notes").
- Add [ORT adopters](https://github.com/oss-review-toolkit/ort/issues?q=is%3Aissue+is%3Aopen+add+to+ort+adopters+)
  - Internal clearance processes take on.
  - Add CARIAD as well.
- Review of https://github.com/oss-review-toolkit/ort/pull/6837.
  -> Done.
- Reporter clean-ups (in context of https://github.com/oss-review-toolkit/ort/issues/6602)
  - Can we remove the Excel reporter? -> Yes
    - Maybe use a `PlainTextTemplateReporter` instead that writes out CSV?
  - Can we remove the Static HTML reporter? -> No
    - It still has the unique (but rudimentary) feature of linking to source locations.
    - Can have deep / direct links to specific violations.

#### 2023-04-13

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-04-06..2023-04-12+label%3A"release+notes").
- Updates to the web-app reporter
  - https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+is%3Aopen+reporter-web-app
  - Blocking Kotlin 1.8.20 due to outdated webpack
- Discussion about how to check modified license texts to judge how big the deviations are
  - Scancode's [`--license-text` option](https://scancode-toolkit.readthedocs.io/en/stable/cli-reference/basic-options.html#license-text-options) does not give you the *full* license text, but only the matched part
  - Embedding all found license texts would blow up ORT's scan result too much
  - Probably looking at [archived licenses](https://github.com/oss-review-toolkit/ort/blob/7df497b47b76d599fe2f68a68c43fc319103f81b/model/src/main/resources/reference.yml#L150) is enough
- Scanning ORT with ORT should be done via the GitHub action for dogfooding and identifying breaking changes early

#### 2023-04-06

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-03-30..2023-04-05+label%3A"release+notes").

#### 2023-03-30

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-03-23..2023-03-29+label%3A"release+notes").

#### 2023-03-23

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-03-09..2023-03-22+label%3A"release+notes").
- Feedback on the ORT Community Day:
  - Have dedicated moderation to avoid people taking up too much speaking time / have a more structured discussion
  - Thursday discussion were hard to follow remotely (mixed Jitsi / Teams experience)
  - It was nice to meet people in person / good number of (international) attendees

#### 2023-03-16 (skipped)

- Skipped due to the [ORT Community Day](https://github.com/oss-review-toolkit/ort/wiki/ORT-Community-Day).

#### 2023-03-09

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-03-02..2023-03-08+label%3A"release+notes").
- Status update on the [ORT Community Day](https://github.com/oss-review-toolkit/ort/wiki/ORT-Community-Day). (@tsteenbe)

#### 2023-03-02

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-02-23..2023-03-01+label%3A"release+notes").
- Status update on the [ORT Community Day](https://github.com/oss-review-toolkit/ort/wiki/ORT-Community-Day). (@tsteenbe)
  - Venue will likely be Bosch IoT Campus, Ullsteinstraße 128, Tempelhof, 12109 Berlin, Germany.
  - Need to agree on the schedule, which type of talks or group discussion would people like to see?

#### 2023-02-23

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-02-16..2023-02-22+label%3A"release+notes").
- Status update on the [ORT Community Day](https://github.com/oss-review-toolkit/ort/issues/6464).
- How to deal with question-type issues?
  - Enable GitHub discussions? Needs to be maintained! (By the community?)
    - Let's go for it as question-type issues can easily be moved to discussions.
  - Redirect via [issue template choosers](https://docs.github.com/en/github/building-a-strong-community/configuring-issue-templates-for-your-repository#configuring-the-template-chooser) to discussions / Slack?
    - Yes, see https://github.com/oss-review-toolkit/ort/issues/6540.
- Try out [Elements](https://chat.lfx.linuxfoundation.org/#/room/#ort-general:chat.lfx.linuxfoundation.org) (provided by LF) again as a replacement for Slack? ([Threaded conversations](https://element.io/blog/introducing-threads-in-beta/) were missing so far.)

#### 2023-02-16

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-02-09..2023-02-15+label%3A"release+notes").
- Reminder: Please participate in the [ORT Community Day](https://github.com/oss-review-toolkit/ort/issues/6464) poll!

#### 2023-02-09

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-02-02..2023-02-08+label%3A"release+notes").
- Please participate in the discission / poll about our first [ORT Community Day](https://github.com/oss-review-toolkit/ort/issues/6464)!

#### 2023-02-02

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-01-26..2023-02-01+label%3A"release+notes").
- Breaking changes in [#6391](https://github.com/oss-review-toolkit/ort/pull/6391):
  - Possible solutions to deal with such breaking changes in the future
    - Separate PR label for format changing PRs.
    - Versioned ORT result.
    - ORT releases: [#1901](https://github.com/oss-review-toolkit/ort/issues/1901)

#### 2023-01-26

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-01-19..2023-01-25+label%3A"release+notes").
- Is [#5629](https://github.com/oss-review-toolkit/ort/issues/5629) already sufficiently covered by `ProjectSourceRule`s now?
  - Yes. Anything as specific as checking for inclusice language should be impplemented as an evaluator rule.
- Discuss [giving advice about package health](https://github.com/oss-review-toolkit/ort/issues/3317).
  - Upvote the issue to show interest, eventually add comments and remarks.

#### 2023-01-19

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-01-12..2023-01-18+label%3A"release+notes").
- Could we remove CVS support?
  - Please run SQL query `SELECT vcs_type, COUNT(*) FROM scan_storage.package_provenances GROUP BY vcs_type;` (for provenance-based storage).
  - Probably add a deprecation warning.
  - Do not address https://github.com/oss-review-toolkit/ort/issues/1998 anymore.

#### 2023-01-12

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2023-01-05..2023-01-11+label%3A"release+notes").
- Switch to / enforce [Conventional Commits](https://www.conventionalcommits.org/) (via [commitlint](https://github.com/conventional-changelog/commitlint))
- Other News
  - Upcoming Events:
    - https://opencollective.com/aboutcode/events/fosdem-2023-fringe-event-foss-license-and-security-compliance-tools-developers-and-users-workshop-bruxelles-2023-02-03-159433c1 @tsteenbe attend
    - https://fosdem.org/2023/schedule/event/sbom_ort/
  - ORT video by @tsteenbe for FINOS: https://youtu.be/mqoW9sfTrqw 

#### 2023-01-05 (first meeting after holiday season)

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-12-15..2023-01-04+label%3A"release+notes").
- Listing of [Copyright statement "stubs"](https://github.com/oss-review-toolkit/ort/pull/6022) without a real holder.
- [Switch to the Semver4j fork](https://github.com/oss-review-toolkit/ort/pull/6154).

#### 2022-12-15 (last meeting before holiday season)

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-12-08..2022-12-14+label%3A"release+notes").
- Discussion about Java 11 vs 17 again: Which should be the default in ORT Dockerfile?
  - It works to use Docker build args to customize the base image.
  - Agreement to use a build arg which defaults to Java 17.
- Questions about ongoing Dockerfile changes
  - Long term goal
  - Caching issues
    - Also see experiments at https://github.com/oss-review-toolkit/ort/pull/5070
- Python analysis might be affected by `python-inspector` issues currently
  - https://github.com/nexB/python-inspector/issues/106
  - https://github.com/nexB/python-inspector/issues/105
- Discussion about simplifying scan storage configuration
  - We'd like to have a simpler way to switch between storages, e.g. in the context of the GitHub action
  - Also see the ongoing work in https://github.com/oss-review-toolkit/ort/pull/5516

#### 2022-12-08

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-12-01..2022-12-07+label%3A"release+notes").
- Status of Java 17 in ORT (@oheger-bosch)
  - Also the revert at https://github.com/oss-review-toolkit/ort/pull/4948
  - Ideas:
    - Use custom Docker images
    - Tell the Gradle tooling API to use a different JDK than the one running ORT
    - Just try analyzing the project with a newer version of Gradle than specified in the wrapper
    - Projects should be able to specify their required JDK via [Gradle's toolchain mechanism](https://docs.gradle.org/current/userguide/toolchains.html)
      - But that probably won't help as the JVM running the *Gradle build* would still be ORT's
- Status for the GitHub Action:
  - @tsteenbe is working in Markdown stage summaries
  - Please test the action and give feedback

#### 2022-12-01

- [Weekly Release Notes](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-11-24..2022-11-30+label%3A"release+notes").
- Show number of [resolved vulnerabilities in web-app report](https://github.com/oss-review-toolkit/ort/issues/5335) (@mnonnenmacher).
  - Discussion about whether we should keep the feature to resolve vulnerabilities independently of rule violations at all.
    - Yes, because:
      - people might use ORT without the evaluator,
      - want to have a way to resolve unapplicable vulnerabilities even if they don't trigger rule violations.
- Remove bootstrapping of scanners (see [this](https://github.com/oss-review-toolkit/ort/pull/6106#discussion_r1034999219) for some context, @sschuberth).
  - Let's do it. For running funTests, scanners need to be either installed on the GitHub action runner, or in the Docker image and also *scanner* funTests need to use Batect to run against the Docker image.
- Update on [GitHub Action for ORT](https://github.com/oss-review-toolkit/ort/issues/3512) (@tsteenbe).
  - It's [public](https://github.com/oss-review-toolkit/ort-ci-github-action) now.

#### 2022-11-24

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-11-17..2022-11-23+label%3A"release+notes").
- Declared license mappings: Only take 100% indisputable ones?
  - https://github.com/oss-review-toolkit/ort/pull/3960
  - https://github.com/oss-review-toolkit/ort/pull/5127
  - Conclusions:
    - Aim to only have 100% unambiguous mappings
    - Make exceptions only for cases where we are very certain that a specific version of a license is meant (despite it being mentioned explicitly), e.g. because other versions of that license existed only for a very short period of time (e.g. Apache-1.0, LGPL-2.0-only)
      - All exceptions need to come with comments in the YAML file
      - If the version is missing in the declared license, usually map to `-only`, unless the license itself defines that omission of a version means "or later"
    - Package-specific mappings should be added as package curations with declared license mappings to the `ort-config` repository
    - Propopsal: Create an new initial PR that just separates existing entries into sections, one for 100% unambiguous mapping, and others (for both declared license and simple mappings)

#### 2022-11-17

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-11-10..2022-11-16+label%3A"release+notes").
- @nnobelis: [Possibility to exclude paths / files within a project from a scan](https://github.com/oss-review-toolkit/ort/issues/5018)

#### 2022-11-10

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-11-03..2022-11-09+label%3A"release+notes").
- https://public.vulnerablecode.io/ is live now 🎉 
- Update from @heliocastro about https://github.com/oss-review-toolkit/ort/pull/6053
  - Runs "natively" on Apple M1 except for ScanCode
- [act](https://github.com/nektos/act), a tool to run GitHub workflow locally, [still does not support caching actions](https://github.com/nektos/act/issues/989) (which was the original reason to take [Batect](https://github.com/batect/batect) into use)

#### 2022-11-03

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-10-27..2022-11-02+label%3A"release+notes").
- Please test the JGit / MINA SSH migration: https://github.com/oss-review-toolkit/ort/pull/6030
- @nicorikken gives update on CI-related work. General goal is to make ORT easy to use in CI. Topics include:
  - Publishing a compliant Docker image; also see
    - https://github.com/oss-review-toolkit/ort-ci-github-action/pkgs/container/ort-base
    - https://github.com/alliander-opensource/ort-container/
  - Improving the GitLab integration
  - Come up with an official GitHub action
  - Share common building blocks across CI systems via some sort of API
  - Credential management
- @maxhbr gives a status update on the Opossum reporter; it still works and is in use :grin:

#### 2022-10-27

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-10-20..2022-10-26+label%3A"release+notes").
- Make [`determineParts`](https://github.com/oss-review-toolkit/ort/blob/ea6d9d9ceadde4d88b5e25940d51b849c63a5b48/utils/ort/src/main/kotlin/CopyrightStatementsProcessor.kt#L90) (and the `Parts` class) public (Porsche is interested)
  - Ok to make these public
- New approach in https://github.com/oss-review-toolkit/ort/pull/5984 to disallow via substring and then allow via exact string match seems feasible

#### 2022-10-20

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-10-13..2022-10-19+label%3A"release+notes").
  - Update from @mnonnenmacher about `python-inspector` state; unfortunately no successful real-life project analysis yet, still open issues
- Filtering of environment variables: https://github.com/oss-review-toolkit/ort/issues/5973
  - Agreement on the general feature. Discussed details about what should be the default environment, and whether includes and / or excludes should be used. @oheger-bosch will update the issue with the current proposal.
- "Skip excludes" for the analyzer: https://github.com/oss-review-toolkit/ort/issues/5968
  - Agreement on the general feature. However, an (important) side-discussion arose about which (if any) semantics are attached to excludes: Does excluding something always imply that it's not distributed? Will have a core developer meeting about that.
- ScanCode messing with Umlauts in Copyrights: https://github.com/nexB/scancode-toolkit/issues/1566

#### 2022-10-13

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-10-06..2022-10-12+label%3A"release+notes").
- Quick discussion about how to provide pip-related configuration (e.g. credentials for private package registries) with the new Dockerfile.
  -> Make sure to use a login shell.
- Closing early due to no more open topics.

#### 2022-10-06

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-09-29..2022-10-05+label%3A"release+notes").
- [Experimental scanner](https://github.com/oss-review-toolkit/ort/pull/5799) will be merged later today
- Discussion about renaming the "ORT Developer Meeting" to something less developer-specific, as attendees are not exclusively developers
  - Currently exsiting meetings:
    - ORT Developer Meeting
    - TSC Meeting
    - Kotlin Core Developer Meeting
  - Proposed new meetings:
    - ORT Community Meeting (regular former "ORT Developer Meeting", deal with more specific topics towards the end)
      - Agreed on the renaming
    - ORT Drop-in Hours (irregular, for users from different time zones that want to join the community)
      - @tsteenbe will do shout-out on Social Media to figure out which hours we need
    - TSC Meeting (irregular, about every 1-2 month)
    - Kotlin Core Developer Meeting (regular, once a week)
  - @mnonnenmacher will create a new Teams invite to rename the ORT Developer Meeting to the ORT Community Meeting
  - Probably need to look at alternatives to Teams again, @tsteenbe already has a Jitsi channel

#### 2022-09-29

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-09-22..2022-09-28+label%3A"release+notes").
- Find a better name for the project ['ort-config/tools/curations'](https://github.com/oss-review-toolkit/ort-config/tree/main/tools/curations). Motivation: Existing Gradle tasks cover more than curations and new tasks inbound, see https://github.com/oss-review-toolkit/ort-config/issues/59 @fviernau.
  - Split into `tools/verification` for CI tasks and `tools/generators` for config generators.

#### 2022-09-22

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-09-15..2022-09-21+label%3A"release+notes").
- Multi-stage Docker status
  - @mnonnenmacher will take over the PR to enhance commit messages.
- Discussion about splitting out examples to ort-config
  - When "disconnecting" examples from ORT core they might break due to ORT changes
  - Proposal: Keep simplifed examples in ORT core, and "real world" examples in ort-config
  - We don't want to have redundancy between examples from different locations
  - Proposal: Move current (simple) examples in ORT core to funTests / assets only, have "real world" examples in ort-config
  - Keep in mind that the `evaluator-rules` and `notifications` direct set up Gradle "wrapper projects" to get auto-comnpletion in ORT scripts

#### 2022-09-15

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-09-08..2022-09-14+label%3A"release+notes").
- Upcoming removal of the legancy scanner infrastructure, see https://github.com/oss-review-toolkit/ort/pull/5799.
  - [Change](https://github.com/oss-review-toolkit/ort/pull/5797#discussion_r971627107) the `PackageScannerWrapper` interface?
- Discuss the changed scope of https://github.com/oss-review-toolkit/ort/pull/5719.
- Request from @porsche-rishisaxena to hightlight which packages have curarions (and which ones) in the web app reporter
  - Semi-related: https://github.com/oss-review-toolkit/ort/issues/1894

#### 2022-09-08

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-09-01..2022-09-07+label%3A"release+notes").
- Update on https://github.com/oss-review-toolkit/ort/pull/4746 by @heliocastro  and @tsteenbe
- Discuss the [draft](https://github.com/oss-review-toolkit/ort/pull/5719) to refactor `CuratedPackage`.
  - Ultimately, we should reorganize what we currently call "curations" / "package configurations" into "metadata corrections" / "legal conclusions".
- Discuss making [arbitrary file checks on the project's source tree in the evaluator](https://github.com/oss-review-toolkit/ort/pull/5679).

#### 2022-09-01

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-08-25..2022-08-31+label%3A"release+notes").
- Update on publishing Docker image 
  - @nicorikken  @heliocastro and @tsteenbe are working on creating a ORT "sources" image e.g. the complete corresponding source code to satisfy open source license obligations.
  - We are currently meeting on a weekly basis directly after ORT dev meeting
  - Our work is using https://github.com/oss-review-toolkit/ort/pull/4746 as a base
  - @marcelbochtler and @mnonnenmacher we hereby notifying Bosch of our intent to merge as agreed in earlier ORT dev meeting - please prepare Bosch infrastructure to use DockerFile from docker/legacy/Dockerfile if you wish to continue using the old image
  - @bennati PR to update ORT for GitLab to make Dockerfile location configurable https://github.com/oss-review-toolkit/ort-gitlab-ci/pull/23
- Let's talk about Excel reporters
  - Do we still need the original [ExcelReporter](https://github.com/oss-review-toolkit/ort/blob/main/reporter/src/main/kotlin/reporters/ExcelReporter.kt)?
  - If only "some" Excel report is needed (the original Excel format was "made up" after all), can we replace it with the [AOSD](https://www.deutscheranwaltspiegel.de/disputeresolution/geschaeftsgeheimnis/in-a-nutshell-alles-was-fuehrende-inhouse-litigators-im-blick-haben-muessen/)-compatible one from https://github.com/oss-review-toolkit/ort/pull/5518?
    - First investigate if there is a JSON -> Excel converter (maybe [Pandas](https://pandas.pydata.org/), [Dasel](https://dasel.tomwright.me/)) that could fulfill the same purpose, and convert an ORT analyer result in JSON format or the evaluated model format to the Excel format that AOSD expects.

#### 2022-08-25 (first meeting after summer break)

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-07-28..2022-08-24+label%3A"release+notes").
- Ask the SW360 community (@heliocastro) about a [milestone release for its client library](https://github.com/oss-review-toolkit/ort/issues/5641)
  - @heliocastro is on it :-)
- Ask @pombredanne about ScanCode topics
  - Current ScanCode issues with our Docker build.
    - @pombredanne will post code lines to address this on Slack.
    - Future ScanCode version will probably also be distributed as self-contained ELFs (using [PyOxidizer](https://github.com/indygreg/PyOxidizer)).
  - Introduce ScanCode 31.0.1.
    - Wait for ScanCode 32, which is due to September?
- ORT's example rules vs. 'ort-config' rules: How to address redundancy?
  - Wherever meaningful, "examples" from https://github.com/oss-review-toolkit/ort/tree/main/examples should be move to meaningful "default configuration" in https://github.com/oss-review-toolkit/ort-config, esp. looking at `evaluator-rules`.
  - @fviernau will file an issue about this.
    - See https://github.com/oss-review-toolkit/ort/issues/5701.
- Adopt https://github.com/alliander-opensource/ort-container to publish latest ORT Docker image resolves https://github.com/oss-review-toolkit/ort/issues/2441 but to would expand it add a sources bundle (which may be incomplete at first but that's a bug)
  - Discussion about whether scanning ORT with ORT to get compliance documents is a prerequisite
    - @tsteenbe says no, will create compliance documents / pointer to source code differently / manually
    - @sschuberth will still create an issue about setting up scanning ORT with ORT schedules jobs
      - We'd require a globally / publicly shared scan store then, also see https://github.com/oss-review-toolkit/ort/issues/1328
      -> See https://github.com/oss-review-toolkit/ort/issues/5696
  - Switching to the [pre-cleared OSADL base image](https://github.com/oss-review-toolkit/ort/issues/2441#issuecomment-940092980) should also be no requirement
- Agree on a date for [copyright workshop](https://doodle.com/meeting/participate/id/er03A92b).

#### 2022-07-28 (last meeting before summer break)

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-07-20..2022-07-27+label%3A"release+notes").
- OSB Alliance / Sovereign Cloud Stack funding for security tooling planned
  - @sschuberth will schedule a TSC meeting with @itrich if funding is indeed going to happen
- Discuss a new reason to eventually [switch the logging framework](https://github.com/oss-review-toolkit/ort/pull/5510): [Log4j2 does not work with Graal native-images](https://github.com/oracle/graal/issues/2008).
  - SLF4J for the API should work.
  - Logback for the implementation [should work](https://github.com/oracle/graalvm-reachability-metadata/tree/master/metadata/ch.qos.logback/logback-classic).
  - No objections from the community to move forward with a migration.
- Consider consolidating `NOTICE_default` and `NOTICE_summary` to something that makes @LeChasseur happy 😉 
  - @sschuberth will come up with a proposal
- Merging of ORT results aka "I want a single report for my microservices repos"
  - https://github.com/oss-review-toolkit/ort/issues/5620
    - This case is about merging results from different repos
  - https://github.com/oss-review-toolkit/ort/issues/4364
    - Porsche's use-case is about results from monorepos, i.e. paths in the same repo; this could ease any merging
- Extend the Evaluator to support "repolinter style" rules https://github.com/oss-review-toolkit/ort/issues/5621
  - Maybe record *all* scanned files (not only those with findings) in scan results to avoid the need to clone the source code again in the evaluator stage
    - This would also allow us to get rid of the pre-calculated SPDX package verification code if we also record the SHA1s of all scanned files
  - Consider to first finish @mnonnenmacher's rules DSL refactoring and generalize `RuleViolation` class to not be tied to licenses
- The ORT developer community will take a summer break until 2022-08-25 😀 

#### 2022-07-21

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-07-14..2022-07-20+label%3A"release+notes").
- @tsteenbe: @heliocastro I did not work on continueing multi-stage docker [PR 4746](https://github.com/oss-review-toolkit/ort/pull/4746) as I was out with food poisoning 
- [Separate authors and copyright holders](https://github.com/oss-review-toolkit/ort/pull/5504)
  @tsteenbe: Set up a dedicated meeting for
  - Curating detected copyrights in file findings: add, remove, map to license
  - Mapping concluded copyrights to concluded licenses
  - Deriving declared copyright holders
- Action item for @tsteenbe Write email on @sschuberth @porsche-rbieniek @fviernau @rishi @marcelbochtler to explain option to curate copyright holders plus doodle for a meeting. Doodle link https://doodle.com/meeting/participate/id/er03A92b
- Question where scanning R project is supported
  @tsteenbe: Yes, it should work but it will be listed Unmanaged, if you want to add package metadata I recommend you add package.spdx.yml to the project.

#### 2022-07-14

*Agenda*

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-07-07..2022-07-13+label%3A"release+notes").
- [Separate authors and copyright holders](https://github.com/oss-review-toolkit/ort/pull/5504)

*Separate authors and copyright holders*

@porsche-rbieniek: Thank you @fviernau for doing a review, I see the PR is approved now what does it take to get it merged 
@tsteenbe: I asked @fviernau not to merge it as I wanted to review the behavior/signature myself. 
@fviernau: I see two issues with this PR but non-blocking its merger, as I presume they will be fixed in the future:
- Currently authors-based copyrights can only be completely overwritten using curations instead being able to add and remove copyrights entries
- Existing bug scanner code assumes the `addToCopyrights()` innnns provided to evaluator and reporter
@tsteenbe: What I believe the workflow this PR is enabling is "detected copyrights a,b,c -> manual analysis copyright d is applicable so via this PR one enable creation to say package curations with copyrights a,b,c,d". This is inconsistent with how ORT works, curations in curations.yml are fixing package metadata only and package configurations should be used for fixing source code finding. We know concluded license is in curations.yml but we had discussion amongst ORT TSC members that we should move concluded_license out of curations to make things more consistent and easy to understand.
@porsche-rbieniek: Below an example of curation we have:

```
- id: "NPM:estraversa:4.3.0"
  curations:
    comment: "Add copyrights for subfile"
    copyright_holders:
       - Copyright (c) 2009-2019 by the contributors listed in CREDITS.TXT
       - Copyright (c) 2009-2014 by the contributors listed in CREDITS.TXT, see https://github.com/llvm/llvm-project/blob/main/...
  vcs:
    type: "git"
    url: "https://github.com/estools/estraverse.git"
```

@tsteenbe: This estraversa curation is incorrect, the package.json per its reference only support an author field (single person) and contributors (multiple people) field see https://docs.npmjs.com/cli/v8/configuring-npm/package-json#people-fields-author-contributors
@tsteenbe: As you can see in https://registry.npmjs.com/estraverse for this package no copyrights have been declared. The "Copyright (c) 2009-2019 by the contributors listed in CREDITS.TXT" in this curation refers a finding in source code so this should be done so adding the copyrights should be done with package configurations, not a curation
@tsteenbe: As copyrights are associated with licenses it makes sense implementation of adding, removing, mapping, overwritting declared copyrights matches declared licenses
@mnonnenmacher: Agree, one first step could be to update PR 5504 to rename `copyrightHolders` to `declaredCopyrightHolders` so it aligns with `declaredLicenses`
@porsche-rbieniek: Please add a comment to PR 5504 to inform @porsche-rbieniek

Discussion between @fviernau, @mnonnemacher, @tsteenbe and @porsche-rbieniek on various ideas how curating copyrights could look like that is consistent with how licenses are currently curated.

Three ways to curate copyrights:

**A. Use curations to fix-up curate copyrights**

The declared copyrights comes package metadata collected by ORT _analyzer_ which can be fixed up using curations.
Note that a lot of package managers do not have copyrights fields only author, contributors, developers which in some case are "mis-used" to convey copyright information. We could implement a parseCopyrights() to from parseAuthors() find copyright statements e.g. entries starting with "copyright" or "(c)"

Below several ideas for how curating declared licenses in curations.yml could look like.

Remove a declared copyright

```
declared_copyright_mapping:
   "MIT": ""
```

Add a declared copyright

```
declared_copyright_mapping:
   "": "Copyright (C) 2022 John Doe"
```

Overwrite all declared copyrights with a single one:

```
declared_copyright_mapping:
   "*": ""
   "": "Copyright (C) 2022 John Doe"
```

Overwrite all declared copyrights with a more than one:

```
declared_copyright_mapping:
   "*": ""
   "": "Copyright (C) 2022 John Doe"
   "": "Copyright (C) 2019 Jane Doe"
   "": "Copyright (C) 2012 Example, Inc"
```

Associate declared licenses with declared copyrights:

```
declared_license_copyrights_mapping:
   "MIT": "Copyright (C) 2022 John Doe"
   "MIT": "Copyright (C) 2019 Jane Doe"
   "Apache-2.0": "Copyright (C) 2012 Example, Inc"
```

**B. Use package configurations to curate detected copyrights**

Introduce a `copyright_finding_curation` in package configurations to curate detected copyrights:

```
id: "NPM::ansi-styles:4.2.1"
copyright_finding_curations:
  - path: "README.md"
    start_lines: "3"
    line_count: 11
    detected_copyright: ""
    reason: "INCORRECT"
    comment: "Copyright only written on project website."
    concluded_copyright: "Copyright (C) 2022 John Doe"
```

d. Associate detected licenses to detected copyrights in a package configuration

```
id: "NPM::ansi-styles:4.2.1"
license_copyright_finding_curation:
  - license: "MIT"
    copyrights:
       - "Copyright (C) 2022 John Doe"
       - "Copyright (C) 2019 Jane Doe"
       - "Copyright (C) 2012 Example, Inc."
```

**C. Use concluded copyright to overwrite both declared and detected**

Introduce the concept of a concluded copyright? Should we introduce this, believe `concluded_license` should be removed from curations as it applies to both declared and detected licenses

```
concluded_copyright: "Copyright (C) 2022 John Doe"
```

**Conclusion of the discussion**

Update the PR 5504 per below listed points, Porsche to accept signature likely will change in the future.

The following action points
1. Rename `copyrightHolders` to `declaredCopyrightHolders` so it aligns with `declaredLicenses` (@tsteenbe)
2. Fill an issue to address the existing bug where scanner code assumes the addToCopyrights is provided to evaluator and reporter. See also https://github.com/oss-review-toolkit/ort/pull/5504#discussion_r915825030  (@fviernau)
3. Organize a workshop to discuss curating both declared and detected copyrights, fill tickets afterwards once we agree on solution. (@tsteenbe)
   Topics to be discussed:
   - Signature to use to add, remove, map and overwrite declared copyrights and licenses
   - Signature to use to add, remove, and overwrite detected copyrights
   - Association of licenses and copyrights
   - Add a license finding to a file using a package configuration
4. Fill an issue to move `concluded_license` out of curations, possibly into it's own config file (@tsteenbe)
5. Fill an issue to introduce `concluded_copyrights` to be aligned with `concluded_license`. (@tsteenbe)


#### 2022-07-07

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-06-30..2022-07-06+label%3A"release+notes").
- TSC decision to simplify ORT copyright statement for all files to `Copyright (C) YearOfCreation The ORT Project Authors (See <https://github.com/oss-review-toolkit/ort/blob/main/NOTICE>)`, see https://github.com/oss-review-toolkit/ort-governance/issues/6
- ORT developer meeting: @MarcelBochtler will add an action item to ort governance to revisit the meeting infrastructure (Jitsy / Teams / ...)
- @tsteenbe and @fviernau will have a look at https://github.com/oss-review-toolkit/ort/pull/5504
- @tsteenbe agreed to have a meeting with @fviernau and @heliocastro regarding https://github.com/oss-review-toolkit/ort/pull/4746.

#### 2022-06-30

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-06-23..2022-06-29+label%3A"release+notes").
- Porsche PRs:
  - https://github.com/oss-review-toolkit/ort/pull/5504 required some test updates
  - ignore code coverage (which is wrong anyway) as these are not required checks to get things merged
  - https://github.com/oss-review-toolkit/ort/pull/5510 has low priority for the community
  - @porsche-rbieniek will provide more pointer to why logback is better / more performant / more lightweight
- Discussion about https://github.com/oss-review-toolkit/ort/issues/5505
  - Array syntax seems to be preferred, should be implemented via a backwards-compatible deserializer
- @mnonnenmacher encourages the community to try out the "new" / "experimental" scanner interface as the legacy implementation will be removed soon-ish

#### 2022-06-23

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-06-16..2022-06-22+label%3A"release+notes").
- Ongoing work from @fviernau to improve GoMod support
  - Almost done, some VCS path issues left
  - Need to ensure that changes to expected results are actually correct
- Discussion about https://github.com/oss-review-toolkit/ort/issues/5483
  - Seems like we have conflicting use-cases for SPDX document files to define project / packages
  - Need to rework [the logic](https://github.com/oss-review-toolkit/ort/blob/507bfad55868211a5a43d9263f1316d1a16d5f68/analyzer/src/main/kotlin/managers/SpdxDocumentFile.kt#L89-L99) that distinguishes between SPDX document files that describe a project vs. a package
  - @tsteenbe will come up with a list of SPDX document scenarios that ORT needs to support
- Discussion about an [NPM / Yarn problem](https://ort-talk.slack.com/archives/C9NNJ54B1/p1655817233114889) with its `resolutions` directive
  - Requires more debugging

#### 2022-06-16

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-06-09..2022-06-15+label%3A"release+notes").
- Announcement that @MarcelBochtler was voted to join the TSC
- @pombredanne introduces https://github.com/nexB/python-inspector, a new tool to detect Python dependencies
  - will be integrated with ORT
  - Slides with current status will be shared
  - @pombredanne is aware of https://github.com/pypa/pip/pull/10771 and related upstream work

#### 2022-06-09

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-06-02..2022-06-08+label%3A"release+notes").

#### 2022-06-02

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-05-19..2022-06-01+label%3A"release+notes").
- Agreement to add `ADOPTERS.md`, see https://github.com/oss-review-toolkit/ort/pull/5409.
- Talk about contributing guidelines in ORT
  - Idea: Enhance `CONTRIBUTING.md` by referring to good PR examples from ORT's own history

#### 2022-05-26 (skipped)

- *Meeting was skipped due to a German holiday.*

#### 2022-05-19

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-05-12..2022-05-18+label%3A"release+notes").
- [Discussion](https://github.com/oss-review-toolkit/ort/pull/5323#issuecomment-1131405506) about the PR to move away from Log4j (@porsche-rbieniek)
- Idea to allow configurable Regex-based [rewriting of URLs in the Downloader](https://github.com/oss-review-toolkit/ort/blob/a8c5331cdb89cfbe1db410d6742ed6352d3ce77a/downloader/src/main/kotlin/Downloader.kt#L64-L85) to cope with funky corporate proxy requirements, like prefixing URLs of changing protocols (@heliocastro)
- @sschuberth will plan for a "contributor training" meeting

#### 2022-05-12

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-05-05..2022-05-11+label%3A"release+notes").
- Update `CONTRIBUTING.md` with more details about PR workflow; maybe also have a separate meeting for new / "young" contributors.
- @pombredanne gives outlook for new ScanCode version (to be released in a month from now)
  - Ask for testing on Apple silicon (@MarcelBochtler will do)
- @tsteenbe has another meeting with SVT tomorrow (they have an interesting workflow)
  - Interest in OSADL-based published ORT image (also see https://github.com/oss-review-toolkit/ort/issues/2441)
  - Experiments with Tekton integration

#### 2022-05-05

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-04-28..2022-05-04+label%3A"release+notes").
- BMW Car IT gives demo about their ORT process and technical implementation.

#### 2022-04-28

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-04-21..2022-04-27+label%3A"release+notes").
- Discussion about https://github.com/oss-review-toolkit/ort/pull/5285, follow-up to create something like a "*Detected*LicenseProcessor" to centralize scanner-specific license mappings. -> https://github.com/oss-review-toolkit/ort/issues/5296
- Discussion about https://github.com/oss-review-toolkit/ort/pull/5012, people will add comments to PR about:
  - State machine probably still needs to reflect the UI changes
  - Nested filter bar should probably be removed
  - Filtering for messages on top-level should filter also (collapse) nested messages
- @tsteenbe meets with SVT (Swedish national broadcaster) on 2022-04-29 to look at ORT use and GitHub integration.
- Take a look at using scan results from ClearlyDefined again (and this [issue](https://github.com/oss-review-toolkit/ort/issues/4540)) as they [seem to have upgraded to ScanCode 30.1.0](https://github.com/clearlydefined/service/blob/5a0d4112df558f2cdedd9f9d92e35d96ec464330/test/providers/summary/scancode.js#L12) by now.

#### 2022-04-21

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-04-14..2022-04-20+label%3A"release+notes").
- Updates from Porsche
  - Update on ongoing Black Duck integration. (@porsche-rishisaxena)
  - Consider getting rid of Log4j because of its bad reputation by now, and technical issues with the Black Duck integration. Proposal is to use Logback. (@porsche-rbieniek)
  - Clarified on misunderstandings about https://github.com/oss-review-toolkit/ort/issues/4519, there's still interest from Porsche to contribute this. (@porsche-rbieniek)
- Taking scan-by-repo into use (@mnonnenmacher).
- Make use of upvoting issues.
- Use logos of ORT users into `README.md` / a dedicated landing page.

#### 2022-04-14

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-04-07..2022-04-13+label%3A"release+notes").
- Discussion about credential management in ORT
  - In the analyzer, we need to pass credentials to the respective package manager (e.g. to NPM via `.npmrc`)
  - In the downloader, we also need to have the same set of credentials, but for OkHttp
  - Where to store credentials in a central place, from where package manager specific / OkHttp authentication could maybe generated?

#### 2022-04-07

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-03-31..2022-04-06+label%3A"release+notes").
- PR discussions
  - https://github.com/oss-review-toolkit/ort/pull/5225 -> approved
  - https://github.com/oss-review-toolkit/ort/pull/5233 -> approved

#### 2022-03-31

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-03-24..2022-03-30+label%3A"release+notes").
- Bosch gives demo about their ORT process and technical implementation.

#### 2022-03-24

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-03-17..2022-03-23+label%3A"release+notes").
- Porsche gives demo about their ORT process and technical implementation.

#### 2022-03-17

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-03-10..2022-03-16+label%3A"release+notes").
- Discussion about the [Python version problem](https://github.com/oss-review-toolkit/ort/issues/3671)
  - It's rather complex and manifold, thus no one is actively working on it, although several users are affacted
  - Work-around: Use a custom Docker image with the required Python version included
- Discussion about [ScanCode false-positives](https://github.com/nexB/scancode-toolkit/issues/2878) again
  - @porsche-rishisaxena will set up a dedicated meeting with @pombredanne to ask what more data he needs to be able to address the issue

#### 2022-03-10

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-03-03..2022-03-09+label%3A"release+notes").
- Need to revise the logic to generate unique SPDX ids in order to add transitive relationships.
- Proposal to agree to a fixed directory structure for curation files (see [OrtConfigPackageCurationProvider.kt](https://github.com/oss-review-toolkit/ort/blob/main/analyzer/src/main/kotlin/curation/OrtConfigPackageCurationProvider.kt)).
- @tsteenbe is leaving HERE Technologies by end of March (new employer to be disclosed 😉, but will still be working with ORT)

#### 2022-03-03

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-02-24..2022-03-02+label%3A"release+notes").
- Problem with automatic numbering of SPDX packages (see https://github.com/oss-review-toolkit/ort/pull/5126)
  - Skipped as no one from HERE attended.
- Call for sharing of package configurations / license findings curations with [ScanCode](https://github.com/nexB/scancode-toolkit/issues/2878).
- How does Porsche implement the upload of pre-created analyzer results from the project teams?
  - Porsche will give a demo on 2022-03-17.
- ScanCode will support a (long) list of files to be included for a scan (instead of specifying files to exclude from a tree).
  - See: <insert issue link>
  - Background: Incremental scans in ORT.
  - Idea: Use a daemon to speed up incremental runs of ScanCode, similar to Gradle.

#### 2022-02-24

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-02-17..2022-02-23+label%3A"release+notes").
- Had a separate meeting on [Update Dockerfile to use multi-stage builds](https://github.com/oss-review-toolkit/ort/pull/4746), see PR comments.
- Update on https://github.com/oss-review-toolkit/ort/issues/4196: @fviernau is fine with not having a feature toggle, but supporting version ranges in package configurations by default, just like for curations.
- Discussions with @pombredanne about the idea to create a public place (repository / database) to store and share ScanCode scan results.

#### 2022-02-17

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-02-10..2022-02-16+label%3A"release+notes").
- Check on https://github.com/oss-review-toolkit/ort/issues/4196 again.
  - Idea: Feature toggle for *both* curation and configuration version ranges; enable both by default. Ping @fviernau again about this.
- Wild-cards for package curation's namespaces / names to tackle `NuGet::Microsoft.NETCore.Platforms:1.0.1` etc.
  - HERE uses (wildcard) issue resolutions to suppress downloader issues / policy violations. In notice generation custom text based on SDK usage is inserted.
  - Idea: Maybe allow wildcards (if enabled) only in global curations, but not in project-local ones?
  - Idea: Introduce "alias names" / placeholders to generally trust SDK vendors.
- High number of `LicenseRef-scancode-*` false-positives in ScanCode 30.1.0.
  - Assemble a list of false-positive keys (and where they occurred) for @pombredanne (ideally also the matched rule).
  - False-positives likely to go down when taking the new main / primary license feature into use (probably not in next stable release yet).

#### 2022-02-10

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-02-03..2022-02-09+label%3A"release+notes").
- License texts for `+` variants of SPDX licenses (https://github.com/oss-review-toolkit/ort/issues/5004, @mmurto)
  - General consensus that it is ok to use the license text of the base license.
- Repository Configuration
  - Allow excluding files in a project subdirectory https://github.com/oss-review-toolkit/ort/issues/5018 (@MarcelBochtler)

#### 2022-02-03

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-01-27..2022-02-02+label%3A"release+notes").
- HERE will be submit declared license mapping it found as after scanning all of its code repositories (inbound next week)
- @porsche-rishisaxena: Missing API functionality in SW360 for the AttachmentController to upload attachments (no DELETE / POST implemented). Does someone else already implemented this functionality? If not Porsche will work on it. @heliocastro documentation is not up to date with the code. SW360 has developer call every Wednesday 10 AM via https://meet.jit.si/sw360-community and Slack channel
- @porsche-rishisaxena having issue with large analyzer result file where it runs ORT runs out of memory. @fviernau do you pass -Xmx? We in HERE use JAVA_OPTS="-Xmx64G". @rbieniek What I would like see is rule of thumb if I have Analyzer results then it's recommend to have 4, 8 GB. @oheger-bosch we have pipelines with different t-shirt sizes s, l, xl with memory sizes machines doing scan. Action item for @rbieniek to create an issue describing the issue and if possible add numbers (nr of packages vs nr of package references), @heliocastro suggested to use https://github.com/bmwcarit/joynr/ as a test case. Action item for @fviernau for scan joynr to see if he can recreate the issue and add outcome to ticket created by @rbieniek.
- SPDXDocument files does not support downloaded from PackageDownloadLocation, @tsteenbe and @heliocastro need this functionality. @oheger-bosch Sebastian is working on integration of SPDX with other package manager. Define a SPDX and reference other projects that use a package manager.
- @heliocastro In the ORT conf file we have multiple time the same configurations e.g multiple same entries for scanner and archive configuration. See https://github.com/oss-review-toolkit/ort/blob/master/model/src/main/resources/reference.conf it has multiple sw360Configuration. @oheger-bosch we use secrets via environment variables, @rbieniek recommends against doing secrets via environment vars. 

#### 2022-01-27

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-01-20..2022-01-26+label%3A"release+notes").
- Status of https://github.com/oss-review-toolkit/ort/pull/4925 (@rbieniek).
  - @rbieniek will continue to work on it.
- Demo of [ORT Workbench](https://github.com/oss-review-toolkit/ort-workbench) (@mnonnenmacher).

#### 2022-01-20

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-01-13..2022-01-19+label%3A"release+notes").
- Why are alternative package configuration providers just fallbacks? Wouldn't it be better if all curations would (at least optionally) be merged? (@mnonnenmacher, see: https://github.com/oss-review-toolkit/ort/pull/4966#discussion_r785793858)
  - Probably there was no "real" / legal reason. If the priority / precedence of curation providers was configurable, taking all matching curations into account would probably be fine.
- Rename main branch from "master" to "main".
  - Announced today, will do the renaming (from within GitHub settings) next Monday (2022-01-24).
- @tsteenbe shared public link to GitLab integration: https://gitlab.com/tsteenbe/ort-gitlab-ci/
  - Will move this to https://github.com/oss-review-toolkit/ and set up a mirror to https://gitlab.com/oss-review-toolkit/
- Share raw SVG ORT assets in private repo

#### 2022-01-13

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2022-01-06..2022-01-12+label%3A"release+notes").
- Should we support scanning local directories that are not under version control? (E.g. by introducing a `LocalFileProvenence`.)
  - Sometimes source code from inaccessible repos needs to be analyzed / scanned, and then the source code is sent over in a ZIP file beforehand.
  - Idea: Let a `LocalFileProvenence` record absolute paths, requiring to run analyzer and scanner on the same machine.
    - @sschuberth will create issue for this feature.
- Change to a generic Copyright header in ORT source code
  - Create issue for people to comment / signoff / consent to the generic Copyright
  - Maybe use a `NOTICE` file to globally collect Copyright entities

#### 2022-01-06

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2021-12-16..2022-01-05+label%3A"release+notes").
- Java 17 LTS? (For performance reasons and to get rid of "illegal reflective access".)
  - Had to be reverted 😢 See https://github.com/oss-review-toolkit/ort/pull/4948.
- [Upgrade to ScanCode 30.1.0](https://github.com/oss-review-toolkit/ort/pull/4916) 🎉 
- Design a logo for the *Notifier* tool. -> Idea: Reuse the existing *Documenter* logo. @tsteenbe will create a design proposal.

#### 2021-12-16

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2021-12-09..2021-12-15+label%3A"release+notes").
- Is the scanners "native-scan-results" directory still needed?
- This is the last developer meeting for this year, see you all in 2022 😄
- Development on GitHub vs GitLab to develop / debug the [GitLab integration](https://gitlab.com/gitlab-org/gitlab/-/issues/7153)
  - GitLab is currently setup up as a [syncing mirror](https://gitlab.com/oss-review-toolkit/ort), but can still push custom branches to
  - @tsteenbe's [video](https://drive.google.com/file/d/1ymOMNMSChJ1I9s51NZdICZ3PPwd0ld81/view?usp=sharing) and [slides](https://static.sched.com/hosted_files/ocs2021/e2/Generating-a-SPDX-SBOM-for-your-code-in-GitLab-CI-using-ORT-Thomas-Steenbergen.pdf) on GitLab integration
- General interest in GitHub integration (action, app) as well
  - See https://github.com/oss-review-toolkit/ort/issues/3512 and https://github.com/oss-review-toolkit/ort/issues/1029; topic for early 2022 also from Bosch DAN side.
- @fviernau is going to prepare an issue to collect typical questions from an OSO perspective and queries we should optimize ORT / the database schema for
- CPE vs PURL to query VulnerableCode
  - Trick question: What's the [PURL](https://github.com/package-url/purl-spec#purl) type for OpenSSL?

#### 2021-12-09

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2021-12-02..2021-12-08+label%3A"release+notes").
- PRs
  - https://github.com/oss-review-toolkit/ort/pull/4826

#### 2021-12-02

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2021-11-25..2021-12-01+label%3A"release+notes").
- PRs
  - https://github.com/oss-review-toolkit/ort/pull/4736
  - https://github.com/oss-review-toolkit/ort/pull/4771

#### 2021-11-25

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2021-11-18..2021-11-24).
- Issues
  - https://github.com/oss-review-toolkit/ort/issues/4744
  - https://github.com/oss-review-toolkit/ort/issues/4694
- PRs
  - https://github.com/oss-review-toolkit/ort/pull/3787
- General
  - How to track CPEs in addition to PURLs? Maybe like SPDX external references?
    - Follow-up in https://github.com/oss-review-toolkit/ort/issues/4755.

#### 2021-11-18

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2021-11-11..2021-11-17).
- @mnonnenmacher gives an update on [how to upgrade ScanCode](https://github.com/oss-review-toolkit/ort/issues/4296#issuecomment-967343953).
  - Add example use of `ScannerCriteria` to `reference.conf`.
- @fviernau will add an issue about creating a new kind of report to compare results of different ScanCode versions; add that to the roadmap.
  - https://github.com/oss-review-toolkit/ort/issues/4717

#### 2021-11-11

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2021-11-04..2021-11-10).
- Sharing of updates regarding making the ScanCode version configurable ([#4523](https://github.com/oss-review-toolkit/ort/pull/4523) will hopefully be merged today).
- Discussion about organizing our work in the common roadmap (added an "Organization" column; Porsche plans for Black Duck integration in Q1 2022).
- Create a public high-level roadmap for contributing parties to align. (@sschuberth)
  - https://github.com/orgs/oss-review-toolkit/projects/3

#### 2021-11-04

- [Recently merged PRs](https://github.com/oss-review-toolkit/ort/pulls?q=is%3Apr+merged%3A2021-10-28..2021-11-03).
- Should `severeIssueThreshold` also apply to `RuleViolation`s? ([#4642](https://github.com/oss-review-toolkit/ort/issues/4642), @sschuberth)
  - No, introduce `severeRuleViolationThreshold`.
- How to map vulnerabilities to Evaluated Model stats? (https://github.com/oss-review-toolkit/ort/issues/4663, @tsteenbe)
  - No mapping of vulnerablites per se, list as is, and additionally create rule violations if you want vulnerabilities to be acted upon.
- Should config file CLI options be moved to the root command to reduce repetition? (@mnonnenmacher)
  - Let's do it: Move common configuration override options to `ort.conf`, implicitly allowing to override via `-P` (which should be documented in `OrtMain`'s help output).
- Align on WoW for new features- propose we clarify new features and their context with issues prior to PRs being created (@tsteenbe)
  - https://github.com/oss-review-toolkit/ort/issues/4629

#### 2021-10-28

- Create issue about plugin examples (@sschuberth)
    -> https://github.com/oss-review-toolkit/ort/issues/4636
- Epic for ScanCode is at https://github.com/oss-review-toolkit/ort/issues/4631 (@sschuberth)
- Issue filed for Black Duck integration at https://github.com/oss-review-toolkit/ort/issues/4632 (@porsche-rishisaxena)
  - Goal is to scan individual packages with multiple scanner, like planned with @mnonnenmacher's new experimental scanner (in the scan-by-repo context)
  - @tsteenbe working on WebApp report improvements to display the scanner results are coming from
- Docker topics
  - Multi Docker PR: https://github.com/oss-review-toolkit/ort/pull/3902
    - Idea is to "steal" ideas like making tool version configurable via Docker build arguments
    - Upgrade to JDK 17 (currently waiting for Gradle 7.3)
    - Use https://github.com/batect/batect (see https://github.com/oss-review-toolkit/ort/tree/batect)
- @maxhbr asks for reference scanner output that includes multiple scanners
    -> Provided by @mnonnenmacher.

#### 2021-10-21

- AsciiDocTemplate Reporter
  - Reporter name changes: AsciiDocTemplate was split up to PdfTemplate, HtmlTemplate, ... (@MarcelBochtler) PR: https://github.com/oss-review-toolkit/ort/pull/4567
- General way of working
  - Problems:
    - Breaking changes are merged, and not properly documented
    - Lack of transparency outside of Bosch and HERE.
  - Proposals:
    - Align on what is the expected behaviour of ORT.
    - Create principles document.
    - Document what we want to implement and what we don't want wo implement (and in include the _why_).
    - Draft a Roadmap in a dedicated roadmap meeting (@tsteenbe)
    - Create issues and discuss the proposal for all non-trivial PRs.
    - Improve documentation regarding the "unspoken functionality".
    - Create and maintain a changelog.
    - Commit messages do not document the "bigger picture".
  - Outcome: 
    - Create working group (3-4 people / 1 per company) to draft a document for "ways of working on ORT".
    - Thomas, Helio, Sebastian, somebody from Porsche, Nico
    - Create an issue for this topic and set up meeting for all the nominated persons. (https://github.com/oss-review-toolkit/ort/issues/4629, @tsteenbe) 
- Epic for ScanCode upgrade needs to be created.
  - @tsteenbe, @fviernau will document how to check existing results, curations, ... with the new ScanCode version.
  - https://scancode-toolkit-reference-scans.readthedocs.io/en/latest/
  - Figure out how to test ScanCode upgrades better in ORT.
- Black Duck integration
  - Issue has to be created first.

#### 2021-10-14

- Should ORT migrate to PURL? (@tsteenbe)
  - Probably technically doable, but a lot of work. Unclear benefit. Low priority compared e.g. to upgrading ScanCode.
- Finally create the epic issue mentioning all issues to deal with on a ScanCode upgrade. (@sschuberth)
- Decision to remove bootstrapping for scanners. E.g. "Getting Started" should be rewritten to use `docker run` commands exclusively.
- All latest & greatest ScanCode license texts are available at https://scancode-licensedb.aboutcode.org/index.json
- ScanCode IO/TK Roadmap: https://github.com/nexB/scancode-toolkit/blob/62d0e84e79942c4dc4755184fa032217f8f5ffef/ROADMAP.rst

#### 2021-10-07

- How to deal with C/C++ packages that are used with different compile flags depending on the project, and thus need different curations based on the project context? (@sschuberth)
  - One approach is to use separate ort.yml files for each variant of the project.
  - Use build tool like Conan to provide information about different product variants. (@heliocastro)
- Demo of the Opossum integration ([#4533](https://github.com/oss-review-toolkit/ort/pull/4533)). (@maxhbr)
  - Currently runs ScanCode in parallel to ORT to capture information from the ScanCode result that is not captured by ORT, for example the full list of files or the content of archives. There are already plans to add at least some of that information to ORT as well. @maxhbr to create an ORT issue for further discussion of the topic.
- Allows curating the PURL, that would also be a useful feature for ORT (https://github.com/oss-review-toolkit/ort/issues/4565, @tsteenbe)
  -> Yes, makes sense.

#### 2021-09-30

- Porsche is testing the helper-cli tool to merge analyzer results (@porsche-rishisaxena)
- Where to put additional copyright holders, `PackageCurationData` or `PackageConfiguration`? -> Preference for `PackageCurationData` to have it next to `authors`.
- Clarify in the OpenChain community that [OppossumUI](https://github.com/opossum-tool/OpossumUI) is *not* an (ORT) server frontend, but "just" a tool to browse results.
  - What is @maxhbr referring to if he claims that ORT run by ScanCode does not capture the same information as running ScanCode directly?
  - October 13th, we do a deep dive on using ORT via the tool + deep dive into ORT internals engineering.
- Sum up the issues we potentially see with a ScanCode upgrade to finally get it done. (@mnonnenmacher)
- Should the developer meeting be held weekly? As we never manage to talk about all agenda items. (@MarcelBochtler)
  - Yes, let's do weekly meetings.
- Rename `master` to `main`? (@sschuberth)
  - Yes, *plan* for doing it. -> Create issue and pre-announcement. (@sschuberth)
- Use `originator` as the "author" in SpdxDocumentFiles? ([#4058](https://github.com/oss-review-toolkit/ort/issues/4058), @sschuberth)
  - Yes, @tsteenbe agrees to do that, for both person and organization (not `supplier`).

#### 2021-09-16

- Update on merging result files ([#4364](https://github.com/oss-review-toolkit/ort/issues/4364), @porsche-rishisaxena)
  - Porsche-internal testing is on-going, will file a PR soon
- Discuss a "delta-analysis" feature ([#4347](https://github.com/oss-review-toolkit/ort/issues/4347), @porsche-rishisaxena)
  - On hold for in in favor of re-creating AOSD statements anew each time
- `RepositoryConfiguration` naming (@sschuberth)
  - Vote for proposals in https://github.com/oss-review-toolkit/ort/issues/4466

#### 2021-09-02

- HERE would be fine with rebuilding the whole scan storage on the pending ScanCode upgrade
- Discuss the recent additions of `package configurations` and `package curations` to the `ort.yml`
  - Revisit whether it's reasonable or should be reverted, see 
    - https://github.com/oss-review-toolkit/ort/pull/4386
    - https://github.com/oss-review-toolkit/ort/pull/4381
  -> Introduce two configuration options to toggle this, default to disabled (to resemble original behavior); local overrides global is fine for now
  - Number of Unique Packages for Violations in Web App Report, see https://github.com/oss-review-toolkit/ort/issues/4017 (@sschuberth)
    - > Do it like https://ant.design/components/table/#components-table-demo-tree-data on same tab view
  - Use https://github.com/oss-review-toolkit/ort/discussions? (@sschuberth)
    -> Disable discussions as we have Slack

#### 2021-08-19

- Black Duck Hub integration (@sschuberth)
  - Porsche (and probably Cariad) would be interested, and could eventually do the contribution
- SARIF file support (@heliocastro, @nicorikken)
  - Proposal is to make SARIF the native ORT format instead of its own YAML files -> needs research if technically possible (e.g. how to represent dependency graphs)
- @tsteenbe announces coming new repo to showcase how to do full GitLab license management integration
  - @tsteenbe, please add links here to public GitLab issues to upvote
- Number of Unique Packages for Violations in Web App Report, see https://github.com/oss-review-toolkit/ort/issues/4017 (@sschuberth)
  - Attracting front-end developers via OpenChain / ACT?
  - Use Kotlin to generate JavaScript / React code?
- Re-introduce Reviewable as it can review commit message now? See https://github.com/Reviewable/Reviewable/issues/507. (@sschuberth)
  - Probably not, stick to current workflow for simplicity.
- Possibility to waive license rule violations of 3rd party packages on project level (@MarcelBochtler)
  - Currently neither possible with [resolutions](https://github.com/oss-review-toolkit/ort/blob/master/docs/config-file-resolutions-yml.md#resolving-policy-rule-violations) nor with [curations](https://github.com/oss-review-toolkit/ort/blob/master/docs/config-file-ort-yml.md#curating-license-findings).
  - How could such a feature look like?
    - Project-local curations and package-configurations in `.ort.yml`.

#### 2021-08-05

- Breaking changes to FossID integration (@nnobelis) -> Ok to do breaking changes, no one except for Bosch is using FossID integration currently
- Updates on various topics:
  - Scan-by-repo (store scan results by repo instead of by package, @mnonnenmacher) 
    - No progress recently due to vacation time
    - Finished by end of August
  - ScanCode upgrade (to version 21.7.30, @fviernau)
    - Python version issue
    - Scan result compatibility issue
    - Finished by end of next week
- Ideas
  - Extend the `requirements` command to not check the version (range), but really for "parsability" of the output generated by the tool
  - Rework bootstrapping: Allow to disable it completely, clearly separate accepted versions from the version to (eventually) bootstrap, align the pub / flutter bootstrapping.
  - Allow to only run `findManagedFiles` from CLI
- Configure the mapping of authors (https://github.com/oss-review-toolkit/ort/issues/4314, @sschuberth)
  - Basic agreement on the feature, need to configure applicable licenses.

#### 2021-07-22 (skipped)

- *Meeting was skipped due to vacation time.*

#### 2021-07-08

- Remove the `packageVerificationCode` from `ScanSummary` as it's SPDX-specific; instead store file SHA1's (which allows to calculate the `packageVerificationCode` any time later) (@sschuberth)
    -> Let's do it. At first without further reorganization of TextLocations / CopyrightFindings / LicenseFindings.
- @tsteenbe and @neubs-bsi will separately talk about https://github.com/oss-review-toolkit/ort/issues/4251 and come up with a test case that should succeed.
- The nasty Python version problem, see https://github.com/oss-review-toolkit/ort/issues/3671, https://github.com/oss-review-toolkit/ort/issues/3873 (@sschuberth)
  -> Approach @pombredanne again to get paid for working on this via ACT.
- Maven profiles: https://github.com/oss-review-toolkit/ort/issues/1774
  -> Try approach via `.ort.yml`.

#### 2021-06-24

- "Hidden" unmapped license issues, see https://github.com/oss-review-toolkit/ort/issues/3324 (@sschuberth)
  -> Agreed to move the reporting of unmapped declared licenses to rules.

#### 2021-06-10

- ORT curations
  - How can we "automatically" reuse curations with concluded licenses for (minor / patch level) version upgrades of the same package?
  -> HERE is not fine with extending package configuration to version ranges due to potential misuse / risks.
  -> The general topic of storing configuration data like curations and / or package configurations in a DB should be discussed in the context of a potential "ORT backend" where storing things in a DB becomes a topic naturally.
  -> Again this is a topic that could be solved by a UI... either a local UI or a web frontend UI
  -> @tsteenbe agreed to port the feature to link to the source code of detected license findings from the Static HTML reporter to the Web App reporter

- Issues
  - Change semantics of `VcsInfo.resolvedRevision` to allow also the analyzer to set it (e.g. from lock files)
    - Also see PRs https://github.com/oss-review-toolkit/ort/pull/4132, https://github.com/oss-review-toolkit/ort/pull/4142
  -> Clarified that the issue was mostly a misunderstanding of what the new `isResolvedRevision` is supposed to mean; [agreed to rename](https://github.com/oss-review-toolkit/ort/pull/4132/commits/8ac7b84cd7ca451c6a83cc86bd814394865ef41f#r649000990) this to something like `isVerifiedRevision` or `isConfirmedRevision`.

#### 2021-05-27

- `originalVcsInfo`
  - PR https://github.com/oss-review-toolkit/ort/pull/3927 requires some scans to be repeated, because scans cannot be matched.
- `resolvedRevision`
  - Analyzer should be able to set the `resolvedRevision`, by reading the meta data from an existing lockfile.
  - Revision field might be symbolic but can also be fixed. `resolvedRevision` is guaranteed to be fixed.
  - Downloader needs to be changed to only download from the `resolvedRevision` (remove fallback).
  - Changes will be made in the "scan-by-repository" change.
  - Maybe rename `resolvedRevision` to make clear that it is the fixed revision.
- Concluded license in nested SPDX projects
  - See: https://github.com/oss-review-toolkit/ort/issues/3509
  - Can already solved via path excludes, but this requires manual work
  - Remove the files from the nested directories from the source tree, but treat them as packages.

#### 2021-05-20

- PRs
  - Clean-up old PRs -> everybody please clean up
  - Also clean up remote branches -> everybody please clean up
  - Who looks at "external" PRs? -> assigned PRs
  - In the future, do a triage of external PRs as part of the developer meetings
- Do not insist on data-class-deserialization vs iterator-based JSON / YAML (at the example of the Cocoapods PR)

#### 2021-04-29

- Pending PRs
  - https://github.com/oss-review-toolkit/ort/pull/3956 -> merged as-is
  - https://github.com/oss-review-toolkit/ort/pull/3913 -> reminder
  - https://github.com/oss-review-toolkit/ort/pull/3145 -> rebased & reminder
- New label "release notes" for changes that should be mentioned in release notes.

#### 2021-04-15

- Code Style
  - Should we start using trailing commas? (@mnonnenmacher)
    - Idea: Only allow / enforce for (statically created) collections / enum that use separate lines for elements.
    - Postpone decision until https://github.com/pinterest/ktlint/issues/709 is resolved.
  - Static private helper functions / properties: Put in `companion object` or top-level (before or after the class)? (@sschuberth)
    - Need to find out which syntax is better callable from Java. Do we need `@JvmStatic`?
    - Public top-level functions pollute global namespace.
    - Better discoverability / auto-completion for `companion object` functions.
    - For now, try: Static functions that are public go to `companion object` / top-level `object`s, private ones go to top-level.
- PR discussion
  - Make [analyzer results non-nullable](https://github.com/oss-review-toolkit/ort/pull/3878#issuecomment-818692086) in ORT result files? (@sschuberth)
    - @fviernau will also review. @sschuberth evtl. needs to reword commit message for clarity.
- ORT curations
  - Move to Postgres? (@sschuberth)
    - HERE has no interest as their workflow is code-review based (Gerrit, GitLab)
    - Rather split into multiple files, like for `PackageConfiguration`s
    - Bosch might add a Postgres provider for curations

#### 2021-03-18

- Talk about ways to merge / create unified reports for projects (in the project management sense, not in the ORT sense) that span multiple repositories. (@sschuberth)
  - HERE does not really have that problem currently.
  - Idea: Artificial "parent" Git repo + submodules, or git-repo manifest.
  - Idea: (Helper-)command to merge ORT (scan) results before passing to reporter. Unclear how to resolve potential conflicts, though.

- Should we implement adding actual and expect files to functional test results in Azure? Azure cuts of big diff in its reports making it difficult for users without a full local setup to determine why a function test is failing. (@tsteenbe)
  - A bit unclear whether Kotest or Azure is the culprit; needs to be investigated.
  - Maybe solve the problem by also moving (fun)tests to GitHub Actions.
  - Somewhat relates to https://github.com/oss-review-toolkit/ort/issues/755.
  - Idea: Configure tests to serialize actual / expected results to rules for failures, and archive these files on Azure.
  - Idea: Find out what local to use to run tests in Docker, see https://www.heise.de/news/Entwicklungsumgebung-IntelliJ-IDEA-2021-1-fuehrt-Java-zielgerichtet-aus-5074000.html.

#### 2021-03-04

- Decide a format for user's license choice configuration. See: [#3396](https://github.com/oss-review-toolkit/ort/issues/3396#issuecomment-786009304) (@MarcelBochtler, @neubs-bsi)
  - Clarified that input for choices should be only one expression, not multiple.
  - Multiple choices should be incremental, i.e. output of first choice is input for second choice.
  - `given` field is optional, if not specified mean "complete expression".
- ORT notifications: How to notify users? Idea: Create notification module and generalize evaluator to "post-processor" than can perform "any" action, e.g. also send mails. (@sschuberth)
  - Agreement that the idea is good and fits into ORT.

#### 2021-02-18

- Best practices for code review:
  - Author documents with 👍🏻 whether a review comment was addressed without any further discussion needed. For simple changes the author may as well resolve the conversion, but for more complex discussion the reviewer should resolve to confirm that the change was addressed as intended. If the author addresses the review comment differently, a comment should be added, and the reviewer must resolve the discussion.
  - Subsequent reviews need to be explicitly requested via the "re-request review" button. (As pushing of new commits does not necessarily mean the PR is ready for another review.)
  - Enable Slack notifications for lacking reviews (separate "notifications" channel).

- Move the [declared authors PR](https://github.com/oss-review-toolkit/ort/pull/3627) forward:
  - Rename `declaredAuthors` field to `authors` and put it between `purl` and `declaredLicense`.
  - @fviernau will do follow-up PR to remove `declaredLicenses` from `PackageCurationData` as `declaredLicensesMapping` is sufficient.

#### 2021-02-04 (first meeting ever)

- Bosch topics:
  - Agreed to address [curating copyright holders](https://github.com/oss-review-toolkit/ort/issues/3400) for now via `PackageCurationData`, which means we need to start capturing author information from package managers.
- HERE topics:
  - Plans to publish a PR to introduce "dynamic" *How-to-Fix*-hints within the next weeks.
  - Publish a new DSL for rules by end of February.