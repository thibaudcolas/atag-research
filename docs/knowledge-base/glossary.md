# Glossary

Terms whose meaning differs between ATAG 2.0, WCAG 3, and the group's usage. Quotes are verbatim; each source label names the definition's force.

## tools

Shorthand for authoring tools. Neither specification defines the shortening, so ATAG 2.0's [`authoring tool`](https://www.w3.org/TR/ATAG20/#def-Authoring-Tool) (normative) applies:

> Any web-based or non-web-based application(s) that can be used by authors (alone or collaboratively) to create or modify web content for use by other people (other authors or end users).

Its four notes count a collection of applications as one tool, cover collaborative authors with different permissions, and exclude software that only collects data, only produces non-web content, or whose output only its own user experiences. WCAG 3 has no term. A UCR requirement's tool-versus-output ambiguity is open ([ATAG#49]).

## authors

**ATAG 2.0** [`authors`](https://www.w3.org/TR/ATAG20/#def-Author) (normative):

> People who use authoring tools to create or modify web content. The term may cover roles such as content authors, designers, programmers, publishers, testers, etc.

**WCAG 3** [`content author`](https://www.w3.org/TR/wcag-3.0/#dfn-content-author) (Exploratory):

> person or persons responsible for the content presented, including word choice, formatting, images, video, audio, and other elements

ATAG defines authors by the tool, WCAG 3 by responsibility for the result, so "content author" is the narrower role. The group's user types are not synonyms: creator and maintainer split ATAG authors by creation and modification, while consumer is the end user of the result. The [27 November 2026 meeting](https://w3c-cg.github.io/atag/minutes/minutes_Nov27_2026) settled that the roles are not mutually exclusive and that content creator and tool creator are different roles, and floated tool creator, tool user, and content user as replacements. Mitchell Evan argued for replacing "author" with "content creator", because WCAG's use of "author" does not line up with ATAG's; the chair warned that "content creator" alone excludes people who use a tool to evaluate it or to build another tool.

## accessible

Neither specification defines it bare, so write the qualifier or the claim it stands for ("conforms to WCAG 2.2 at Level AA", "meets Part A").

- ATAG 2.0 (normative) [`accessible content (WCAG)`](https://www.w3.org/TR/ATAG20/#def-Accessible-Web-Content): content that would conform to WCAG 2.0 at Level A, AA, or AAA assuming its technologies are accessibility supported, with the note that even AAA conformance may not make content "accessible to individuals with all types, degrees, or combinations of disability".
- ATAG 2.0 (normative) [`accessible authoring tool user interfaces`](https://www.w3.org/TR/ATAG20/#def-Accessible-Authoring-Interface): meets the success criteria of a level in Part A.

WCAG 3 defines [`accessibility supported`](https://www.w3.org/TR/wcag-3.0/#dfn-accessibility-supported) and the accessibility support set, not accessibility itself.

## Terms still to define

The ATAG 2.0 review's list: content, author, authoring tool, authoring session, automatic, generate, prompting, developer control, preferences and requirements, display or render rather than present. See the [review findings](atag-cg/atag-2-review.md#definitions).
