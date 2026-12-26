# Clean code

- Choose names that reveal intent and match local vocabulary.
- Keep functions focused and use existing project boundaries.
- Share logic when duplication is real and a common abstraction makes the code clearer.
- Validate untrusted input at the appropriate boundary; return useful errors and preserve diagnostic context.
- Keep comments for rationale or non-obvious constraints, not narration of the code.
- Remove dead code introduced by the change. Avoid unrelated cleanup.
- Optimize after identifying a real constraint or measured bottleneck.
- Make the smallest change that fully meets the acceptance criteria.
