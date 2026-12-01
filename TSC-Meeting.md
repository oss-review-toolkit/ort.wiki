This page hosts the agenda of upcoming TSC meetings.
The meeting minutes will be published in the [ort-governance repository](https://github.com/oss-review-toolkit/ort-governance/tree/main/minutes).
As per the [project charter](https://github.com/oss-review-toolkit/ort-governance/blob/main/CHARTER.md) TSC meetings are open to the public, please ping us on [Slack](http://slack.oss-review-toolkit.org) to get invited to the meeting.

### Agendas

#### Next

- Review open governance issues: https://github.com/oss-review-toolkit/ort-governance/issues
- Can we close [Proposal for formation of Business User Working Group](https://github.com/oss-review-toolkit/ort-governance/issues/43)?
- Update on [Investigate migrating ORT domains to LFX](https://github.com/oss-review-toolkit/ort-governance/issues/46)?

#### 2027-01-05

- Clean up GitHub teams:
  - The ci-devs team gives people write access to repositories and several members have not been active in a very long time.
  - The core-devs team seems redundant as it has the same members as the tsc team.
- Review open governance issues, most show no activity for a very long time.
  - Are assignees actually planning to act on these issues?
  - What about unassigned issues?
- Proposal: Always track action items from TSC meetings as governance issues for transparency.

#### 2026-12-01

- Grooming of https://github.com/oss-review-toolkit/ort-governance/issues.
- Follow-up e-mail to FossID about scheduled deprecation of the integration in ORT by early next year due to missing development support.

#### 2026-07-07

1. Agree who's taking meeting minutes.
1. Review open tasks from previous meetings.
    1. https://github.com/oss-review-toolkit/ort-governance/pull/47
1. Vote about making @lamppu a committer.
1. Add a label for "user reported" issues to projects. (Needed in combination with the "occtet" label.)
1. With ORT now having a [Breaking Change Policy](https://github.com/oss-review-toolkit/ort/wiki/Breaking-Change-Policy), we should discuss how to handle breaking changes going forward - specifically, when they are justified, when a backwards-compatible implementation is preferable, and when a change should be avoided altogether if it isn't strictly necessary.

#### 2026-06-02

0. Review open tasks from previous meeting.
1. How to proceed with [Check for the presence of (SPDX) files](https://github.com/oss-review-toolkit/ort/pull/11910)?
  ➡️ Clarify with SPDX WG how to interpret the spec WRT `filesAnalyzed` / `hasFiles`.

#### 2026-05-05

0. Review open tasks from previous meeting minutes.
1. Formally vote on the [planned ORT Business Working Group](https://github.com/oss-review-toolkit/ort-governance/issues/43).
2. Decide how to continue with python-inspector and nuget-inspector

#### 2025-12-02

0. [TSC meeting minutes for 2025-11-04](https://github.com/oss-review-toolkit/ort-governance/pull/41) ✅ 
1. Reschedule meetings via LF PCC? ✅ 
2. Discuss about when to "block" a PR by clicking "Request changes" (nits, asking questions, etc.)
3. ~Discuss https://github.com/oss-review-toolkit/ort/pull/11039.~ (Has been closed in favor of a PR that was merged meanwhile.)
4. Discuss [Forgejo CI/CD integration](https://github.com/oss-review-toolkit/ort/issues/11044). ✅ 
5. Discuss ["ORT Bom" Proposal](https://github.com/oss-review-toolkit/ort/issues/10182) ✅ 
   - Maybe consider [adding transitive dependencies to existing SBOMs](https://github.com/oss-review-toolkit/ort/issues/11165)
6. Discuss: Should we add individual contributor to ORT's  NOTICE? ✅ 

#### 2025-11-04

1. STA grant - SOSEF project

Items not finished in previous meeting:
4. There have been recent meetings about project governance for which no meeting minutes have been published as required by section 4E of the charter.
6. Make a decision how to continue with python-inspector and nuget-inspector.

#### 2025-10-14

1. Clean up https://github.com/orgs/oss-review-toolkit/teams.
2. Publicly list TSC members and committers and any other roles (like the TSC chair mentioned in the charter).
    1. TSC members are listed here, but not explicitly called TSC members:
    https://github.com/oss-review-toolkit/ort-governance?tab=readme-ov-file#minutes
3. Who is the "series manager" mentioned in the charter?
4. There have been recent meetings about project governance for which no meeting minutes have been published as required by section 4E of the charter.
5. Support projects like ort-ci-* or orthw-* appear unmaintained, there is no development activity and the authors do not respond to issues and PRs. What should we do with them?
6. Make a decision how to continue with python-inspector and nuget-inspector.