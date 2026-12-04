# Use cases and requirements draft

The group's main deliverable is a Use Cases and Requirements report: "a document that we can use as our foundational set of use cases and requirements" (Wendy Reid, [25 September 2026](https://w3c-cg.github.io/atag/minutes/minutes_Sep25_2026)). The [charter](https://w3c-cg.github.io/atag/ATAG_Charter.html) calls it a non-normative report identifying "the key use cases and requirements for both authoring tools and the content they produce". The [first draft][ATAG#34] was merged and published in October 2026 from the `atag-ucr` branch, structured by authoring actions ([2 October 2026](https://w3c-cg.github.io/atag/minutes/minutes_Oct02_2026)).

## Contents

| Section                  | Contents                                                                                                             |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| Introduction             | Two subsections, user types and tool functions, with no prose of its own.                                            |
| User types               | Creator (originator), maintainer (modifies or maintains), and consumer (end user of the result).                     |
| Authoring tool functions | 15 functions, each on a spectrum from the most basic to the most advanced implementation.                            |
| Use cases: creation      | Media content, technical content, and control over content creation.                                                 |
| Use cases: modification  | Editing content, adding accessibility metadata, and exporting content.                                               |
| Use cases: validation    | Checking accessibility, and repairing issues.                                                                        |
| Requirements             | 23 statements in four groups: tool accessibility (6), authoring accessible content (7), validation (4), outputs (6). |

ReSpec numbers the headings: the eight use cases are 2.1.1 to 2.3.2 and the four requirement groups 3.1 to 3.4. The 23 requirement statements are list items, not headings, so they get no number of their own. The group's [issue template][ATAG#44] works around that by stacking the section number with the position in the list, as in "3.1.5" for the fifth statement under 3.1 or "2.1.1. Point 2" for the second point of 2.1.1. The group deferred giving each statement its own heading on [16 October 2026](https://w3c-cg.github.io/atag/minutes/minutes_Oct16_2026), because it would make the table of contents dense. Statements below are cited the template's way.

The functions run from rich text, audio, video, image, diagram, voice, programming, and VR/XR/3D CAD editing interfaces, through collaborative editing, version control, annotations, and templates, to generative AI or LLM interfaces, previews, and translation. The list is not wired to the rest of the document: eight of the 15 functions (diagram, voice, collaborative editing, version control, annotations, templates, generative AI or LLM interfaces, previews) never reappear in a use case or requirement. Audio, video, and image editing reappear only as content types in the first use case, programming and CAD only as items in the second, and rich text and translation only in requirements.

## Feedback

Since 26 November 2026, comments on the draft's authoring tool requirements have a GitHub issue template, "Comment the UCR (Authoring tool accessibility)" ([ATAG#44]), which asks whether a sub-point should be added, updated, or removed. It covers the tools themselves, not the content requirements. Issues filed with it are open commentary rather than changes to the draft:

- 1.1 User Types: creators and maintainers are also consumers of another authoring tool, so the three roles overlap across chains of tools ([ATAG#46], with the same point raised as a discussion in [ATAG#45]).
- 3.2.1 Automatically generated content: review before publication, disclosure of what was generated, protection of author-provided features, and reversibility, also for the automatic fixes allowed by 3.3.3 ([ATAG#47]).
- Other points from the 27 November walkthrough, filed in issues as they come up. Agreed so far: the roles are not mutually exclusive, content creator and tool creator are separate roles, and the roles stay introductory; tool creator, tool user, and content user were floated as replacements, as was structuring user actions above the use cases ([27 November 2026](https://w3c-cg.github.io/atag/minutes/minutes_Nov27_2026)).

This workspace filed three further comments on 3.1.3, 3.1.4, and 3.1.6 on 27 November 2026, listed in [UCR feedback](../../cg-contributions/ucr-feedback.md).

## What the draft does not cover

Checked on 4 December 2026 against the published draft, which has not changed since 7 October 2026, and against the `atag-ucr` branch, which holds unpublished editorial fixes.

- Structure: the Introduction section has no prose of its own, only its two subsections, and the abstract is one sentence. The published draft ends with an empty `glossary` section carrying no heading or content; the branch adds the heading only, and the working document has a glossary tab ([9 October 2026](https://w3c-cg.github.io/atag/minutes/minutes_Oct09_2026)).
- No AI or agent use case. "AI" and "LLM" each appear once, in the function list; nothing covers agentic or iterative authoring, cost and token warnings, or responsibility chains ([9 October 2026](https://w3c-cg.github.io/atag/minutes/minutes_Oct09_2026), [16 October 2026](https://w3c-cg.github.io/atag/minutes/minutes_Oct16_2026)). The consumer side, where an agent reads the tool's output, is raised in [ATAG#51] with three proposed user needs. The nearest open items are [ATAG#47] on automatically generated content and [ATAG#48] to [ATAG#50] on the tool accessibility statements.
- No reference to WCAG, EN 301 549, or Section 508, and no conformance model. Nothing says what applies to a tool whose only interface is an API, although the charter names headless and API-driven platforms.
- Personal-use content is in scope by consensus but not written in ([9 October 2026](https://w3c-cg.github.io/atag/minutes/minutes_Oct09_2026)).
- CAD still carries a TODO asking whether CAD files have accessibility features.
- Normative keywords are inconsistent: 14 "must" and 4 "should" across the 23 statements, while 3.1.2 ("supports"), all four validation statements, and 3.4.1 to 3.4.4 carry neither.
- Several statements duplicate each other: 3.1.6 and 3.4.5 both cover multiple languages and scripts, 3.2.6 and 3.4.1 both cover storing accessibility metadata, and 3.2.5 and 3.3.2 both cover extension support.
- Four fixes exist on the branch but not in the published draft: "one or more accessible formats" instead of "multiple accessible formats" in the export use case, "Accessibility evaluation and validation" as the validation heading, "modification or transformation" in the modification lead, and the glossary heading ([16 October 2026](https://w3c-cg.github.io/atag/minutes/minutes_Oct16_2026)). The published page, the branch, and the Google Doc can therefore disagree.

The draft is written in a Google Doc and published to ReSpec from the `atag-ucr` branch, which the chair merges between meetings, so changes arrive in batches and unpublished branch commits are invisible to readers of the published draft. Structural decisions behind it are in [Decisions and open questions](../../cg-contributions/open-questions.md); candidate contributions are in [contribution ideas](../../cg-contributions/contribution-ideas/README.md).
