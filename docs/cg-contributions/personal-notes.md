# Personal notes

Not private, just informal notes for personal reference and brainstorming.

## 2026-11-13, first meeting

- [Proposed ATAG Working Group charter](https://www.w3.org/2026/11/proposed-atag-wg-charter.html)
- Running at the same time as the CG? capacity?
- Spreadsheet: 2026 Provision Management
  - Provisions: success criteria. Methods: what you can do to meet the requirements
  - Categorize ATAG relationship, "how would ATAG handle this"
    - Two options:
      - ATAG as a method
    - Other options:
      - Provision: success criteria
      - Method: something you can do to meet the requirements
      - Supplemental
      - Informative
      - None
  - Try different approaches / more nuanced categorization?
    - Provide examples
    - Degree of relevance
  - Types of authoring tools? Shared definition?

The proposed relationship values and open questions from this meeting are written up in [WCAG 3 provisions review](wcag3-provisions-review/wcag-3-provisions-review.md).

## 2026-11-20, provisions exercise

- Chaired by Miriam Fukushima. The group walked the sheet together rather than splitting it, aiming at a first instinct on every provision before refining.
- Rémi Bétin: methods in WCAG 3 are informative, defined in the [WCAG 3 Explainer](https://www.w3.org/TR/wcag-3.0-explainer/#dfn-methods) with techniques, examples, and tests. That collides with the "informative" option more than expected.
- Charles Hall: assertions are a different animal from provisions, and headed vs headless tools change who owns the outcome — in a headed CMS the error-to-field association happens under the hood, not by the author.
- Lisa Liskovoi: granularity is the open question — keep ATAG at "supports WCAG" or list the features a tool must have.
- Mitchell Evan: read it as prioritization, not a yes/no relationship.
- Minutes: [20 November 2026](https://w3c-cg.github.io/atag/minutes/minutes_Nov20_2026).

Written up in [WCAG 3 provisions review](wcag3-provisions-review/wcag-3-provisions-review.md#second-pass).

## 2026-11-27, UCR walkthrough

- Chair Miriam Fukushima restarted from the draft itself: instead of classifying WCAG 3 provisions, read the UCR point by point and file an issue for each point that is unclear, wrong, or missing, then fix the draft before comparing it to WCAG.
- 1.1 User Types dominated. Agreed: the roles are not mutually exclusive, content creator and tool creator are different roles, and the three user types are introductory rather than used throughout the document.
- Tool creator, tool user, and content user were floated as replacements. Jutta Treviranus wanted Part A and Part B kept apart; Lisa Liskovoi wanted user actions (designing, building, developing) above the existing use cases.
- Mitchell Evan argued "author" in WCAG means the opposite of ATAG's author, and suggested "content creator" instead; the chair worried that narrows the audience to people who create content directly.
- Mike Gifford raised [ARRM] as the model: role-based breakdowns make a complicated standard understandable, and ATAG could distinguish itself from WCAG by addressing roles at the source rather than the finished page.

Written up in [Use cases and requirements draft](../knowledge-base/atag-cg/ucr.md#feedback).
