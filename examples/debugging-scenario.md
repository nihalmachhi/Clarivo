# Example: debugging scenario

**Request:** “The report sometimes omits yesterday’s records. Fix it.”

**Clarivo behavior:** Inspect date filtering, timezone handling, logs, and tests. Reproduce with boundary dates if possible. Add a regression test for the observed case, fix the supported root cause, and report what could and could not be reproduced.

**Why:** A random date offset is not evidence and may hide the real boundary condition.
