# WCAG 3 provisions review

The group is reviewing every provision of the [WCAG 3](https://www.w3.org/TR/wcag-3.0/) draft to decide its relationship to ATAG. The starting point is a spreadsheet of WCAG 3 provisions with a choose-one "Relationship to ATAG" column: **Provision**, **Method**, **Supplemental**, **Informative**, or **None**, plus a free-text notes field (Wendy Reid, [13 November 2026](https://w3c-cg.github.io/atag/minutes/minutes_Nov13_2026)). The provisions under review are listed in [WCAG 3 provisions relevance](wcag-3-provisions-relevance.md).

## Initial choices

For the “Relationship to ATAG” column, the options are:

- **Provision**: Could this be a provision in ATAG, or is there an ATAG provision that could be created from this? (Provision = success criteria)
- **Method**: Would ATAG offer a method for this provision?
- **Supplemental**: Would ATAG offer a supplemental resource for this provision?
- **Informative**: Is this provision related to ATAG, but in an informative way (not a requirement, but referring to this provision would help make a provision in ATAG clearer)?
- **None**: There is no relationship between ATAG and WCAG for this provision outside of the established one (ATAG-compliant authoring tools conform to WCAG)

## Proposed choices

The discussion in [ATAG#38] proposes replacing those choices, and allowing more than one per provision:

| Proposed choice                                 | Relationship it records                                                                                                                                |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Add a core provision in ATAG for this provision | ATAG gains an equivalent requirement. Participants doubted this applies to any provision.                                                              |
| Add a supplemental provision in ATAG            | ATAG gains a requirement that supports, but does not duplicate, the WCAG provision. Participants doubted this applies to any provision.                |
| Add a method in WCAG                            | WCAG gains a method describing how an authoring tool helps authors meet the provision, by enabling, prompting for, or checking the accessible outcome. |
| Add informative content in WCAG                 | WCAG refers readers to ATAG without adding requirements.                                                                                               |
| High, medium, or low ATAG relevance             | Replaces the binary "None" answer with a graded one. Participants expected no provision to be truly unrelated.                                         |
| Unclear                                         | The group has open questions before it can classify the provision.                                                                                     |

## Open questions

The exercise covers the ATAG relationship to content requirements only, equivalent to ATAG 2.0 Part B; every WCAG provision is assumed to apply to the authoring tool's own interface, as in Part A. Open questions from the 13 November meeting:

- **Two ways of testing.** Members argued every provision is potentially related to ATAG, so classification should record which relationship applies rather than whether one exists (Mitchell Evan).
- **Per tool type.** Relevance varies by category of authoring tool, so a single classification may need a tool-type dimension (Miriam Fukushima). The chair preferred keeping the first pass high level.
- **Methods are unsettled.** AGWG has not published a format for WCAG 3 methods. One method may satisfy several provisions, and meeting a provision may need both the authoring tool capability and the author's action (Lisa Liskovoi, Mitchell Evan).
- **Conformance testing is out of scope for now.** Identifying ATAG as a WCAG method should not widen WCAG testing, but could open the door to an ATAG conformance evaluation (Charles Hall, Miriam Fukushima).

The group also wants ATAG to be named in WCAG 3 where relevant, because vendors and authors look to WCAG rather than ATAG, and authoring tools shape conformance from the start. See [ATAG CG](../../knowledge-base/atag-cg/README.md#status) for where this fits among CG work items.

## Second pass

The group worked through the provisions together on [20 November 2026](https://w3c-cg.github.io/atag/minutes/minutes_Nov20_2026), recording a first instinct for each before refining, with the rest of the sheet to follow in later meetings. The discussion sharpened the classification:

- **Assertions excluded.** WCAG 3 assertions are not provisions and are not required to conform; the spreadsheet marks them in its own column, and Charles Hall suggested skipping those rows. The boundary is moving in WCAG 3 itself: [Multi-step process provisions](https://github.com/w3c/wcag3/pull/701) moves "All steps listed" to an assertion and adds provisions in its place, which closed [issue 445](https://github.com/w3c/wcag3/issues/445), [issue 446](https://github.com/w3c/wcag3/issues/446), and [issue 892](https://github.com/w3c/wcag3/issues/892) on 2 December 2026, and [issue 990](https://github.com/w3c/wcag3/issues/990) proposes moving "Time limits conveyed" from supplemental requirement to assertion. A row classified as a provision can therefore become an assertion, and drop out of the exercise, without any ATAG decision.
- **Part A and Part B column.** The chair agreed to add a column recording whether a relationship concerns the accessibility of the authoring tool itself or of the content it produces (Jutta Treviranus), because the same provision can relate differently on each side.
- **Methods are informative.** A WCAG 3 method is "detailed information, either technology-specific or technology-agnostic, on ways to meet the requirement as well as tests and scoring information" (Rémi Bétin, quoting the [WCAG 3 Explainer](https://www.w3.org/TR/wcag-3.0-explainer/#dfn-methods)). That makes "method in WCAG" overlap with "informative content in WCAG" rather than being a distinct degree of relationship.
- **Method or provision, not both?** Evelyn Wightman's captions example — the tool needs a mechanism to add and edit captions, which is both a method for the WCAG provision and a requirement on the tool — left open whether every method also implies an ATAG provision (Lisa Liskovoi could not find a counterexample).
- **Prioritization or yes/no.** Mitchell Evan read the exercise as ranking where to spend effort, since every non-assertion provision relates to ATAG in principle. Charles Hall and the chair kept the yes/no framing, separating what a tool could do from what it is typically used for.

The chair framed the point of the exercise as making WCAG know when to reference ATAG rather than restating WCAG in ATAG, and raised an unanswered adoption question: whether a tool developer starts at ATAG and stays there, or moves between ATAG and WCAG.

## Pause for the UCR walkthrough

The [27 November 2026 meeting](https://w3c-cg.github.io/atag/minutes/minutes_Nov27_2026) paused the provision classification and went back to the Use Cases and Requirements draft: read it point by point, file an issue wherever a point is unclear or missing, resolve those, update the draft, and only then compare it to WCAG. The user types took most of the hour (see the [UCR notes](../../knowledge-base/atag-cg/ucr.md#feedback)); the classification spreadsheet was not touched.

## AGWG thread on incorporating ATAG

After its [10 November 2026 meeting](https://www.w3.org/2026/11/10-ag-minutes.html), AGWG opened [Incorporating ATAG](https://github.com/w3c/wcag3/discussions/970) to collect alternatives to a proposed "authoring tool badge" in WCAG 3. The stated constraints match this review: ATAG and WCAG should work together without duplicating work, TPAC suggested ATAG content acting as methods within WCAG with both specifications pointing to one repository, and WCAG should address user-generated content in some form. The thread is open, with no alternative chosen.

Comments since 10 November keep to that split. One proposes a WCAG requirement that "content that enables users to provide content meets the relevant requirements of ATAG", plus assessing user-provided content in its own scope, and argues against merging the repositories in favour of clear interfaces between the two specifications. On responsibility, the suggestion was that a company that runs or sells an AI is responsible for what that AI produces, while locally run AI acts for the user. No alternative has been adopted.
