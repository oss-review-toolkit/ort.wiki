# Commercial Tools

This is a lose (ever growing) collection of commercial tools that (partly) fulfill a similar purpose as ORT, might be competing to some extend, and / or for which ORT offers an integration.

| Tool (alphabetical order) | Comment |
| ------------------------- | ------- |
| [Black Duck SCA] | [Supports](https://community.synopsys.com/s/article/what-are-the-differences-between-build-detectors-and-buildless-detectors-in-Detect) both "build detectors" and "buildless detectors". |
| [BlackBerry Jarvis] | Software composition analysis and security testing for embedded systems. |
| [Cybellum] | |
| [Debricked] | Uses [SCANOSS] for snippet scanning. |
| [FOSSA] | |
| [FossID] | Can use ORT for dependency analysis. Was [acquired](https://snyk.io/news/snyk-acquires-fossid-to-accelerate-worldwide-developer-first-security-adoption/) by [Snyk]. |
| [Nexus IQ] | Both "binary" and "manifest" [analysis](https://help.sonatype.com/iqserver/analysis). and Also see the [Sonatype OSS Index](https://ossindex.sonatype.org/) and [Sonatype Lift](https://lift.sonatype.com/). |
| [Snyk] | |
| [WhiteSource](https://www.whitesourcesoftware.com/) | |

[Black Duck SCA]: https://www.synopsys.com/software-integrity/security-testing/software-composition-analysis.html
[BlackBerry Jarvis]: https://blackberry.com/jarvis/
[Cybellum]: https://cybellum.com/
[Debricked]: https://debricked.com/
[FOSSA]: https://fossa.com/
[FossID]: https://fossid.com/
[Nexus IQ]: https://www.sonatype.com/products/intelligence/
[Snyk]: https://snyk.io/
[WhiteSource]: https://www.whitesourcesoftware.com/

# Open Source Tools

This is a lose (ever growing) collection of Open Source tools that (partly) fulfill a similar purpose as ORT, esp. when it comes to dependency analysis, and / or for which ORT offers an integration.

| Tool (alphabetical order) | Comment | Capabilities (*) |
| ------------------------- | ------- | ---------------- |
| [Bibliothecary] | Powers https://libraries.io/. | [Dependency Analysis](https://github.com/librariesio/bibliothecary/tree/0c8efd7/lib/bibliothecary/parsers) |
| [Component Detection] | | [Dependency Analysis](https://github.com/microsoft/component-detection/blob/main/docs/feature-overview.md) |
| [Dependency-Check] | Part of [OWASP](https://owasp.org/), [companion to Dependency-Track](https://docs.dependencytrack.org/odt-odc-comparison/).| [Dependency Analysis](https://github.com/jeremylong/DependencyCheck/tree/main/core/src/main/java/org/owasp/dependencycheck/analyzer) |
| [FOSSA-CLI] / [Spectrometer] | Powers FOSSA. | [Dependency Analysis](https://github.com/fossas/fossa-cli/tree/4e6cced/analyzers) (also see [language strategies](https://github.com/fossas/spectrometer/tree/0ee7ea1/docs/references/strategies/languages) and [supported languages](https://docs.fossa.com/docs/supported-languages)) |
| [FOSSLight Hub] | Originally created by LG Electronics. | [Dependency Analysis](https://github.com/fosslight/fosslight_dependency_scanner), [License Scanning](https://github.com/fosslight/fosslight_source_scanner), [Snippet Scanning](https://github.com/fosslight/fosslight_source_scanner), [Vulnerability Reporting](https://github.com/fosslight/fosslight) |
| [it-depends] | | Dependency Analysis, Vulnerability Reporting |
| [LicenseFinder] | Powers by default [GitLab's license management]. | [Dependency Analysis](https://github.com/pivotal/LicenseFinder/tree/02f925d/lib/license_finder/package_managers), [License Scanning](https://github.com/pivotal/LicenseFinder/tree/4dda5bc/lib/license_finder/license) |
| [ScanCode] | ORT's default scanner. | [License Scanning](https://github.com/nexB/scancode-toolkit) |
| [SCANOSS] | First Open Source snippet scanner. | [Snippet Scanning](https://github.com/scanoss/engine) |
| [Synopsys Detect] | Formerly known as [Black Duck Hub Detect]. | [Dependency Analysis](https://github.com/blackducksoftware/synopsys-detect/tree/a0d1979/detectable/src/main/java/com/synopsys/integration/detectable/detectables) |

(*) *One or more of: Dependency Analysis, License Scanning, Snippet Scanning, Vulnerability Reporting*

[Bibliothecary]: https://github.com/librariesio/bibliothecary/
[Black Duck Hub Detect]: https://github.com/blackducksoftware/hub-detect/tree/41bc385/src/main/groovy/com/blackducksoftware/integration/hub/detect/bomtool/
[Component Detection]: https://github.com/microsoft/component-detection/
[Dependency-Check]: https://github.com/jeremylong/DependencyCheck/
[FOSSA-CLI]: https://github.com/fossas/fossa-cli/
[FOSSLight Hub]: https://github.com/fosslight/fosslight/
[GitLab's license management]: https://docs.gitlab.com/ee/user/compliance/license_compliance/
[it-depends]: https://github.com/trailofbits/it-depends/
[LicenseFinder]: https://github.com/pivotal/LicenseFinder/
[ScanCode]: https://scancode-licensedb.aboutcode.org/
[SCANOSS]: https://www.scanoss.com/
[Spectrometer]: https://github.com/fossas/spectrometer/
[Synopsys Detect]: https://github.com/blackducksoftware/synopsys-detect/