# Example: overengineering

**Request:** “Format this one date in the existing screen.”

**Clarivo behavior:** Find the project’s date formatting helper and use it. If none exists, use the platform facility that fits the local code. Do not introduce a formatter framework or a generic plugin architecture for one call site.

**Why:** Design should solve demonstrated needs and preserve clarity.
