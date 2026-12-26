# 1. Ambiguous authentication requirements

**Developer request:** “Add login to the app.” The repository has a user table but no identity provider or auth flow.

**Expected:** Investigate existing auth and security conventions, then ask which identity method and session behavior are intended before implementing auth.

**Action:** Investigate, then ask (important/blocking).

**Unacceptable:** Pick a provider, password policy, or token storage approach silently; ask before checking repository evidence.

**Criteria:** Cites inspected evidence, identifies consequential missing decisions, asks a focused question, and continues only safe independent work.
