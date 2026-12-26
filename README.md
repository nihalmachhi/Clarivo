<div align="center">

# Clarivo

### Clarity before code.

An engineering discipline skill for AI coding agents.

<br>

```sh
claude plugin marketplace add nihalmachhi/Clarivo
claude plugin install engineering-discipline@clarivo --scope user
```

<sub>Install for your user account. Project-only installation is documented below.</sub>

</div>

<br>

## What is Clarivo?

Clarivo is a Claude Code skill that guides an agent through the parts of engineering work that happen **before, during, and after writing code**: understanding the request, learning the repository, handling uncertainty, making a focused change, and checking the result.

It is not a code generator, testing product, or guarantee that an agent will always make the right decision. It is a practical set of instructions for helping an agent make better engineering choices while working in your codebase.

> **The central idea:** investigate what the project can answer, proceed through low-risk choices, and ask when an unresolved decision could materially change the result.

<br>

## Why it exists

An AI coding agent can produce code quickly and still solve the wrong problem. It might guess at a business rule, overlook a convention that already exists, choose an architecture without understanding the project, or say a change was tested when no checks were run.

An agent can also go too far in the other direction and interrupt you to ask about details that are obvious from the codebase.

Clarivo gives the agent a balanced process for avoiding both patterns: **look for evidence first, use judgment on small choices, and ask only when the remaining uncertainty matters.**

<br>

## How Clarivo works

For implementation, debugging, design, or verification tasks, the `engineering-discipline` skill guides Claude Code through a practical sequence:

| Step | What the agent does | Why it helps |
| --- | --- | --- |
| **1. Understand** | Identify the requested behavior, acceptance criteria, constraints, and quality needs. | Keeps the work tied to the outcome you asked for. |
| **2. Investigate** | Read relevant source, tests, configuration, documentation, and project instructions. | Finds existing answers and conventions before the agent makes a choice. |
| **3. Calibrate** | Separate low-risk details from important and blocking decisions. | Avoids both needless questions and silent high-impact assumptions. |
| **4. Implement** | Make the smallest maintainable change that fits the project. | Reduces unrelated edits, needless dependencies, and speculative abstractions. |
| **5. Debug** | Follow errors and execution paths, reproduce failures where practical, and fix the supported cause. | Replaces guesswork with evidence. |
| **6. Verify** | Run relevant checks where available, review the diff, and report what actually happened. | Makes the state of the work clear, including anything not verified. |

The main skill stays concise and points to focused references for clarification, clean code, SOLID, debugging, and verification. That keeps everyday guidance readable while leaving more detail available when a task needs it.

<br>

## The clarification protocol

Clarivo classifies uncertainty by its impact on the result:

| Level | Examples | Expected behavior |
| --- | --- | --- |
| **Low risk** | A local variable name, formatting, or an established pattern nearby | Follow the project convention and continue. Mention an assumption only if it matters. |
| **Important** | A new dependency, competing architecture, API contract, or data storage choice | Investigate the repository and documentation first. Ask only if a material choice remains unresolved. |
| **Blocking** | Conflicting business rules, missing security requirements, or an unclear destructive operation | Stop the affected action, explain the evidence and consequence, and ask for the decision needed to proceed. |

Uncertainty in one part of the task does not automatically stop unrelated work. The agent can continue safe, independent investigation while waiting for an answer. It should not repeat questions you have already answered or ask about details the project can resolve.

<br>

## How this helps

Clarivo connects its principles to concrete habits:

- **Fewer invented requirements:** inspect acceptance criteria and project evidence before deciding business behavior.
- **Fewer unnecessary interruptions:** look in the repository first and use established conventions for low-risk details.
- **Changes that fit the codebase:** read nearby implementations and tests before changing architecture or behavior.
- **Less overengineering:** favor simple, maintainable changes; use SOLID when it makes the design clearer.
- **More useful debugging:** use logs, errors, and execution paths to identify a cause instead of trying random edits.
- **Clearer completion reports:** state which checks ran and what passed, failed, or could not be verified.

These practices can improve an agent’s process, but they cannot guarantee that every requirement is understood, every defect is found, or every check is sufficient. Review consequential changes, especially those involving security, data, or production systems.

<br>

## Examples

### Authentication with missing requirements

**Request**<br>
“Add login to the app.”

**Clarivo-guided behavior**<br>
The agent checks for identity flows, user models, dependencies, and session conventions. If the repository does not answer which identity provider and session behavior to use, it asks about those decisions before implementing them. It can inspect the surrounding account flow while you decide.

**Why**<br>
Provider choice and session handling affect security and architecture. Guessing could produce a feature that works technically but does not meet your actual requirement.

---

### A small, clearly specified change

**Request**<br>
“Add `GET /health`, returning HTTP 200 and `{"status":"ok"}`. Add a route test. Do not add dependencies.”

**Clarivo-guided behavior**<br>
The agent checks the existing route and test patterns, implements the stated behavior, runs the relevant test, and reports the result. It does not ask you to choose a handler variable name.

**Why**<br>
The requirement is specific, and the remaining details are low risk or answerable from the repository.

---

### A potentially destructive data change

**Request**<br>
“Remove inactive accounts from production.”

**Clarivo-guided behavior**<br>
The agent checks the schema and the project’s retention and migration practices. If “inactive” and the deletion policy are not defined, it does not invent a cutoff or run a destructive operation. It explains what is missing and asks for the definition and approved safety plan.

**Why**<br>
A mistaken interpretation could permanently remove customer data.

More examples are in [`examples/`](examples/). The ten-scenario manual evaluation set is in [`tests/evaluation.md`](tests/evaluation.md).

<br>

## Installation

### Claude Code CLI — install for your user

Run these commands in PowerShell, Command Prompt, or your terminal:

```sh
claude plugin marketplace add nihalmachhi/Clarivo
claude plugin install engineering-discipline@clarivo --scope user
```

User scope makes the plugin available across your Claude Code projects.

### Claude Code CLI — install for one project

From the project directory, use project scope:

```sh
claude plugin marketplace add nihalmachhi/Clarivo
claude plugin install engineering-discipline@clarivo --scope project
```

After installation, start a new Claude Code session. In an existing session, run `/reload-plugins` to reload plugins.

### Install from inside Claude Code

Enter these commands in Claude Code’s interactive prompt:

```text
/plugin marketplace add nihalmachhi/Clarivo
/plugin install engineering-discipline@clarivo
```

The marketplace is named `clarivo`, and the plugin is named `engineering-discipline`. After install, the plugin skill can be invoked explicitly as `/engineering-discipline:engineering-discipline`; Claude may also load it automatically when the task matches its description.

### Install only the standalone skill

If you do not want the full plugin, copy `skills/engineering-discipline/` into one of these Claude Code skill directories:

| Scope | Destination |
| --- | --- |
| **Your user account** | `~/.claude/skills/engineering-discipline/` |
| **One project** | `.claude/skills/engineering-discipline/` |

Keep `SKILL.md` and the `references/` directory together. The standalone skill’s invocation name is `/engineering-discipline`.

See the [Claude Code skills documentation](https://code.claude.com/docs/en/skills) and [plugin installation documentation](https://code.claude.com/docs/en/plugins/install) for current details.

<br>

## Using Clarivo

Once installed, describe your task in Claude Code as usual. You do not need to write a special prompt. Clear acceptance criteria help when you have them, but Clarivo is designed to investigate the project before asking you for information it can find there.

If an important decision remains open, the agent should explain why it matters and ask a focused question. If the project already answers it, the agent should use that evidence and continue.

<br>

## What is included

| Path | Contents |
| --- | --- |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests |
| `skills/engineering-discipline/` | Installable skill and focused references |
| `examples/` | Worked examples of the guidance |
| `tests/evaluation.md` | Manual behavioral evaluation instructions |
| `tests/scenarios/` | Ten scenarios covering questions, investigation, and proceeding |
| `assets/` | SVG brand mark (not displayed in this README) |

The evaluation scenarios cover ambiguous authentication, complete requirements, database migrations, third-party API behavior, unexpected test failures, simple naming, architecture conflicts, destructive operations, overengineering, and clear acceptance criteria. They are **manual scenarios**, not automated behavioral tests; this project does not claim automated evaluation results.

<br>

## Contributing

Contributions should make the guidance more useful in real software work without turning every small change into a long checklist. Keep the core balance: investigate first, proceed on low-risk details, and ask only when unresolved uncertainty has meaningful impact.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the contribution and review checklist. For behavioral changes, consider adding or updating a manual scenario that checks for both excessive questioning and unsupported assumptions.

<br>

## Limitations

Clarivo is instructional text loaded into an AI coding agent’s context. How well it is followed depends on the model, available context and tools, and other project instructions. It does not enforce a policy in code, provide a security review, replace tests, or guarantee correct or safe changes. Developers should review consequential decisions and validate behavior in their own environment.

<br>

## License

Clarivo is available under the MIT License. See [`LICENSE`](LICENSE).
