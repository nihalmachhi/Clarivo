# SOLID principles in practice

SOLID is a set of design heuristics, not a demand to create classes or interfaces.

- **Single responsibility:** group behavior that changes for the same reason; keep unrelated policy separate.
- **Open/closed:** use an extension point when real variation is expected, not for hypothetical futures.
- **Liskov substitution:** implementations of an abstraction should preserve its promised behavior.
- **Interface segregation:** keep contracts focused on the needs of their consumers.
- **Dependency inversion:** isolate volatile or external details when doing so simplifies policy and testing.

Prefer existing project patterns. Use composition where it clarifies collaboration. A direct function or small module is often better than an abstraction with one speculative implementation.
