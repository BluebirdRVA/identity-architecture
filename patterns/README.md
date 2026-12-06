# Identity architecture patterns

Vendor-neutral design patterns help architects and implementers solve recurring identity problems and verify that the solution works.

## Choosing a pattern

Start with the design question. Check the identity population, trust boundaries, and assumptions against your environment. Then use the tradeoffs and validation steps to decide whether to adopt the pattern.

For example, when a worker leaves, an architect needs to know both whether the application disabled the account and whether an existing session can still reach protected resources. A useful offboarding pattern explains who verifies each outcome and what to do if the results differ.

## Contributing a pattern

Describe the problem, when the pattern applies, the proposed design, alternatives, and consequences. Give implementers at least one observable success condition and one failure case. Cite the relevant sections of primary sources and identify decisions left to the adopting organization.

[Authoring templates](../templates/) · [Standards and guidance](../sources/) · [Repository catalog](../README.md)
