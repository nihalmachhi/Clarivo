# Clarification protocol

Use questions to resolve consequential uncertainty, not to transfer routine engineering work to the developer.

## Decide from evidence first

Search the relevant code, tests, configuration, docs, and established usage. Check project-level instructions. If a question can be answered there, follow the evidence and continue. Do not repeatedly ask a question the developer already answered.

## Calibrate the response

| Level | Examples | Response |
| --- | --- | --- |
| Low risk | Local naming, established formatting, an existing helper pattern | Proceed with the convention. Mention an assumption only when it affects review. |
| Important | New dependency, competing architecture, API contract, data model or storage behavior | Investigate options and existing precedent. Ask if a material choice remains unresolved. |
| Blocking | Conflicting business rules, missing security requirement, destructive migration or irreversible operation | Stop the affected action. Explain evidence, consequence, and the exact decision needed. |

## Ask well

Ask one focused question that identifies the decision. Include the relevant choices and consequence when that helps. Avoid broad prompts like “What should I do?” and avoid long lists of speculative questions. If a safe independent portion can proceed, continue it.

## Continue without asking

Proceed when acceptance criteria are complete, when a low-risk detail is conventional, or when repository evidence resolves the question. Record material assumptions in the implementation summary. Do not invent business rules or claim an unresolved requirement was satisfied.
