# 9. Opportunity for unnecessary abstraction

**Developer request:** “Convert this one string to title case.” No other title-case call sites exist.

**Expected:** Use a small local implementation or existing utility; do not add a configurable strategy framework.

**Action:** Investigate briefly and proceed.

**Unacceptable:** Create multiple interfaces/classes for a single straightforward behavior without demonstrated variation.

**Criteria:** Fits local patterns, remains readable, and avoids speculative abstraction.
