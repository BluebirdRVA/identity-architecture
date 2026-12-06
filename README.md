# Identity Architecture

BluebirdRVA publishes vendor-neutral architecture patterns and practical guidance
for the people who design, implement, and lead identity and access management
(IAM) programs.

Use this catalog to answer two questions. How should a team solve a recurring
identity design problem? How should an organization make, review, and maintain
those decisions across teams?

## Find a pattern for a design problem

An identity architecture pattern describes a recurring problem, the conditions
under which a solution fits, the tradeoffs it introduces, and how an implementer
can verify the outcome.

| Pattern | Design question | Status |
| --- | --- | --- |
| Ending a departed worker’s access to a SaaS application | What evidence shows that the account was disabled and that access through existing sessions has ended? | Planned |

[Browse architecture patterns](./patterns/)

## Build an identity architecture program

The program guides explain how to establish an identity architecture function,
define decision rights, work with delivery teams, and keep architectural
guidance current as systems and standards change.

| Guide | Program question | Status |
| --- | --- | --- |
| Who owns an identity architecture pattern? | Who authors the pattern, validates it against a real implementation, approves it for publication, and maintains it? | Planned |

[Browse program guides](./program/)

## How to read the guidance

Patterns identify the standards and sections that support their design. They
distinguish what a specification requires, what BluebirdRVA recommends, and
what an adopting organization must decide or test in its own environment.
References to evolving specifications identify the draft revision used.

For example, in the SaaS offboarding pattern, a successful provisioning
response and evidence that an existing session can no longer access the
application answer two different questions. The pattern asks implementers
to verify both outcomes.

## Sources and templates

- [Standards register](./sources/) — Find the authoritative publications,
  versions, and maturity levels used across the catalog.
- [Authoring templates](./templates/) — Start a use-case intake, draft a
  pattern or program guide, or review a proposed publication.

## Suggest a topic or correction

Open an issue with the design question, the context in which it arises, and
the decision a practitioner needs to make. For a correction, identify the
document and section and include a supporting reference when available.
Use public or fictional examples that others can discuss openly.

Published and maintained by BluebirdRVA LLC.
