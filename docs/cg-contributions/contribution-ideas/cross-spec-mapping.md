# Cross-spec mapping

A structured mapping from ATAG 2.0 to WCAG 3, and from ATAG 2.0 to ARRM tasks, built as a chain of pre-existing mappings: ATAG 2.0 to WCAG 2, WCAG 2 to WCAG 3, and ARRM to WCAG 2.

The two derived mappings come out of the chain: ATAG to WCAG 3 through the first two edges, and ATAG to ARRM tasks by running the ATAG-to-WCAG 2 edge against ARRM's own WCAG 2 data.

Feasibility differs sharply per edge. Edges 1 and 3 already exist as machine-readable data. Edge 2 does not exist in any form, and the group that owns it has said it will not exist until WCAG 3 nears adoption.

## Edge 1: ATAG 2.0 to WCAG 2

Partially available, at coarse granularity.

ATAG 2.0 binds 13 of its 63 success criteria to WCAG levels: those whose title ends in "(WCAG)". Each states that meeting WCAG 2.0 Level A meets the ATAG criterion at Level A, and so on. The set is `A.1.1.1`, `B.1.1.1`, `B.1.1.2`, `B.1.2.1`, `B.1.2.2`, `B.2.1.1`, `B.2.2.1`, `B.2.2.2`, `B.2.3.1`, `B.2.4.1`, `B.3.1.1`, `B.3.2.1`, `B.4.2.1`. The [ATAG implementation report](https://www.w3.org/WAI/AU/CR20/ImplementationReport) and the [Tester Training](https://www.w3.org/WAI/AU/CR20/TestingTraining/index.html) both use the same count.

Those 13 bind to WCAG as a whole, not to individual success criteria: "meet the WCAG 2.0 success criteria", with the level selector applied. So edge 1 is at best 13 ATAG criteria each mapping to a set of 61 WCAG 2.0 criteria (86 in WCAG 2.2), filtered by level. No ATAG document enumerates WCAG 2.0 success criteria per ATAG criterion.

The one fine-grained artefact is Appendix A of [Implementing ATAG 2.0](https://www.w3.org/TR/IMPLEMENTING-ATAG20/), "Gathering Accessibility Information from Authors". It gives a 61-row table, one row per WCAG 2.0 success criterion, naming the "accessibility information" the criterion depends on. 34 of the 61 rows say N/A, meaning that criterion can be met without any stored accessibility information and so places no demand on an authoring tool's data model. The 27 non-N/A rows are the useful subset for a tool-capability mapping.

The table's level column is stale for the media criteria: `1.2.1`, `1.2.2` and `1.2.3` are given as Level AA where WCAG 2.0 has them at A, and `1.2.4` and `1.2.5` as AAA where WCAG 2.0 has them at AA. All five are one level stricter than the Recommendation, which suggests the table tracks a WCAG 2.0 draft. This is the only per-criterion ATAG-to-WCAG artefact found, so it needs both the level correction and the 2.0 to 2.2 delta applied before reuse.

Part A's own SCs also mostly reduce to `A.1.1.1` for web-based tools: `A.3.1.1`, `A.3.1.4` and `A.3.2.2` each note in Implementing ATAG that web-based tools already meet the requirement via `A.1.1.1`. A web-based tool's Part A conformance is therefore largely WCAG 2 conformance of its interface. That makes edge 1 near-identity for Part A, and the interesting work sits in Part B.

## Edge 2: WCAG 2 to WCAG 3

Does not exist. This is the blocker for the whole idea.

WCAG 3's own front matter commits to it: "the Working Group will provide transition support materials, which may use mapping and other approaches to facilitate migration". The [WCAG 3 deliverables wiki](https://github.com/w3c/wcag3/wiki/Publications-%26-Deliverables) lists "Mapping between WCAG 2 and WCAG 3" under informative publications. [WCAG 3 issue 284](https://github.com/w3c/wcag3/issues/284) has tracked the request since 2021, and Alastair Campbell's 2026 comment on it says the mapping "is going to be done, but not yet". On [WCAG 3 issue 506](https://github.com/w3c/wcag3/issues/506), closed as retro-compatibility feedback, he adds that a mapping document will be produced "once it's closer to recommendation".

The structural reason it is not started: WCAG 3 provisions carry no WCAG 2 provenance. The 245 provision files under `guidelines/groups/` have no field for a source success criterion, and only one cites WCAG 2 at all, an editorial note in `single-flash` about the contrast algorithm. The `Sequencing` column in the group's WCAG 3 review spreadsheet marks 97 of 256 provisions as "1 WCAG 2", but no published definition of that column exists in the WCAG 3 repo, wiki, or synced issues, so treat it as a lead to confirm with the editors rather than a usable mapping.

Third parties are filling the gap and finding the same problem. [WCAG 3 issue 941](https://github.com/w3c/wcag3/issues/941) reports an audit tool that curated its own n:m mapping of 49 signal-reachable WCAG 2.2 criteria onto 46 outcomes, and warns that without an official annex every third party will invent a different bridge. A follow-up comment on 28 November 2026 raised the set to 51 criteria checked row by row against the published text, with three that map to nothing (2.4.5 Multiple Ways, 2.5.8 Target Size, and 3.2.2 On Input) and a few that reach only supplemental requirements. That privately curated mapping shows edge 2 is tractable by hand, at the cost of expert judgment the Working Group has not reviewed.

## Edge 3: ARRM to WCAG 2

Available, verified, and higher quality than expected.

ARRM ships two CSVs under `_data/arrm/`. `arrm-wcag-sc.csv` gives 87 rows, one per WCAG success criterion including the obsolete `4.1.1`, with a Primary, Secondary, or Contributor marker per role. `arrm-all-tasks.csv` gives 266 tasks, each already carrying its `WCAG SC` number, main role, and Primary/Secondary/Contributor ownership. So ARRM to WCAG 2 is not a mapping to build: it is a join key that already exists in both directions.

Shape of the data, which dictates what an ATAG-to-ARRM mapping would look like:

| Property                    | Value                                                                                 |
| --------------------------- | ------------------------------------------------------------------------------------- |
| Tasks                       | 266                                                                                   |
| Distinct SCs                | 87                                                                                    |
| Mean tasks per SC           | 3.1 (median 2)                                                                        |
| SCs with more than 10 tasks | 2 (`1.3.1` at 49, `1.1.1` at 22)                                                      |
| Roles                       | Content Authoring, Visual Design, UX Design, Front-End Development, Business Analysis |
| SCs with no task rows       | 0                                                                                     |

Fan-out is uneven but not pathological. Two SCs carry 27% of all tasks, and most carry two or three.

One defect to work around: ARRM [ARRM#141] reports that three WCAG 2.2 criteria appear as `3.2.7`, `3.2.8`, `3.2.9` where they should be `3.3.7`, `3.3.8`, `3.3.9` (Redundant Entry, Accessible Authentication Minimum, Accessible Authentication Enhanced). Confirmed in the mirror: the task rows use the correct `3.3.x` numbers while the SC table uses `3.2.x`, so a naive join on SC number drops three tasks and invents three phantom rows. The issue is open and unfixed.

## What the chain would actually produce

Composing edge 1 and edge 2 yields ATAG to WCAG 3 at the granularity edge 1 allows: coarse. Each of the 13 WCAG-bound ATAG criteria would map to a set of WCAG 2 criteria, and each of those to a set of WCAG 3 provisions, with multiplicities multiplying. The result is a many-to-many table whose rows say things like "B.3.1.1 Checking Assistance relates to WCAG 2 criteria including 1.1.1, which maps to WCAG 3 provisions such as `image-alternatives-equivalent`". That is defensible but weak, and it inherits edge 2's absence, which means it would have to assert mappings the Working Group has explicitly deferred.

Composing edge 1 and edge 3 yields ATAG to ARRM tasks with better fidelity, because edge 1 is fine-grained for the 27 actionable WCAG criteria in Appendix A and edge 3 is exact. The Part B criteria that reference specific accessibility information (`B.2.3.1` text alternatives, `B.2.4.1` templates, `B.3.1.1` checking, `B.3.2.1` repair) land on concrete ARRM task clusters. For example `B.2.3.1` Alternative Content is Editable names text alternatives for non-text content, which is WCAG `1.1.1` and its 22 ARRM tasks, under three ID prefixes (`IMG`, `CSS`, `SCT`). Their primary owners split 10 Front-End Development, 8 Content Authoring, 3 UX Design, 1 Business Analysis, so the composition has to carry roles through rather than assume one owner.

Two properties make the ATAG-to-ARRM direction more useful than it first appears. ARRM's roles are team roles, not tool capabilities, so the mapping's real content is "which authoring tool features relieve which role's tasks", which is exactly the vendor-priorities framing already in the [contribution ideas](README.md#vendor-priorities). And ARRM is a WAI resource under active maintenance, so an ATAG-to-ARRM crosswalk has a plausible home, unlike a third-party WCAG 3 mapping.

## Assessment

| Edge               | Status                                                  | Effort to build                            | Risk                                                           |
| ------------------ | ------------------------------------------------------- | ------------------------------------------ | -------------------------------------------------------------- |
| ATAG 2.0 to WCAG 2 | Partial: 13 level-bound SCs, one 61-row table from 2015 | Days, if restricted to the 27 non-N/A rows | Low, but stale; needs the 2.0 to 2.2 delta                     |
| WCAG 2 to WCAG 3   | None exists, not started by AGWG                        | Weeks of expert judgment                   | High: pre-empts a deferred WG deliverable, will be invalidated |
| ARRM to WCAG 2     | Already a join key in ARRM's data                       | Hours                                      | Low, plus [ARRM#141]                                           |

Verdict: the ATAG to ARRM half is feasible now, mostly by joining data that already exists, and is worth doing. The ATAG to WCAG 3 half is not feasible on pre-existing mappings, because the one edge everything depends on is the one nobody has built. Building it ourselves would mean hand-authoring a WCAG 2 to WCAG 3 mapping that AGWG has scheduled for after WCAG 3 nears Recommendation, which contradicts the "keep new analysis to a minimum" constraint and would be the largest and least durable part of the work.

Recommended split: deliver the ATAG to ARRM chain as a report, and treat ATAG to WCAG 3 as blocked on [WCAG 3 issue 284](https://github.com/w3c/wcag3/issues/284) with a stated dependency. If the WCAG 3 half is wanted anyway, the honest scope is a narrow slice — the 13 WCAG-bound ATAG criteria against the WCAG 3 provisions that already carry an ACT rule (6 rules under `informative/act-rules/web/`), where at least the WCAG 3 side has testable anchors.

## Fit with existing group work

The [WCAG 3 provisions review](../wcag3-provisions-review/wcag-3-provisions-review.md) is already this mapping in reverse, one provision at a time, with a "Relationship to ATAG" column. 64 of 256 rows are classified so far (24 Method, 21 Provision, 14 None, 5 Supplemental). An ATAG-to-WCAG 3 mapping built independently would duplicate and likely contradict that column. Any proposal here should either feed that review or cite it, not run parallel to it.

[AGWG's Incorporating ATAG thread](https://github.com/w3c/wcag3/discussions/970) sets the same constraint from the other side: avoid duplicating work, and let ATAG content act as methods within WCAG from a single repository. A separate mapping document sits awkwardly against that.

## References

- [ATAG 2.0](https://www.w3.org/TR/ATAG20/): 63 success criteria, 31 in Part A, 32 in Part B, across 24 guidelines.
- [Implementing ATAG 2.0](https://www.w3.org/TR/IMPLEMENTING-ATAG20/): Appendix A, the 61-row WCAG 2.0 accessibility-information table.
- [ATAG 2.0 Implementation Report](https://www.w3.org/WAI/AU/CR20/ImplementationReport): "Success Criteria Dependent on WCAG 2.0", the 13-criterion count.
- [WCAG 3 deliverables](https://github.com/w3c/wcag3/wiki/Publications-%26-Deliverables): lists the WCAG 2 to WCAG 3 mapping as informative.
- [WCAG 3 issue 284](https://github.com/w3c/wcag3/issues/284): the 2021 request for a mapping, still open.
- [WCAG 3 issue 506](https://github.com/w3c/wcag3/issues/506): retro-compatibility and compliance debt; closed, with the mapping "once it's closer to recommendation" promise in a comment.
- [WCAG 3 issue 941](https://github.com/w3c/wcag3/issues/941): a third party's hand-curated 49-to-46 WCAG 2.2 to outcomes mapping.
- [Incorporating ATAG](https://github.com/w3c/wcag3/discussions/970): AGWG on incorporating ATAG without duplicating work.
- [ARRM]: tasks and WCAG SC responsibilities, with downloadable CSVs.
- [ARRM#141]: the `3.2.7`–`3.2.9` numbering defect.

See [CG contribution ideas](README.md) for the other ideas and their asks.
