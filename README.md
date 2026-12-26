# Clarivo

**Clarity before code.**

## Install with Claude Code CLI

```sh
claude plugin marketplace add nihalmachhi/Clarivo
claude plugin install engineering-discipline@clarivo --scope user
```

Clarivo is an engineering discipline skill for AI coding agents. It gives Claude Code a repeatable way to understand a task, inspect the project, handle uncertainty, make proportionate changes, and report what it actually verified.

Clarivo is not a code generator, a software testing product, or a promise that an agent will always make the right decision. It is a set of practical instructions intended to improve the quality of the agent’s decisions while it works in your codebase.

## The problem Clarivo addresses

An agent can produce code quickly and still solve the wrong problem. It may guess at a business rule, miss a convention that already exists in the repository, choose an architecture or dependency without understanding the project, or describe a change as tested when no checks were run. At the other extreme, an agent can interrupt constantly to ask about details that the codebase already answers.

Clarivo addresses both failure patterns with a simple rule: **investigate what can be learned, proceed through low-risk choices, and ask when an unresolved decision materially affects the result.**

## What Clarivo does

When a task calls for implementation, debugging, design, or verification, the `engineering-discipline` skill guides Claude Code through these steps:

1. **Understand the requested outcome.** Identify the behavior the developer wants, acceptance criteria, constraints, and any important quality requirements.
2. **Inspect the project before deciding.** Read relevant source, tests, configuration, documentation, and project instructions. Learn which language, frameworks, architectural boundaries, and conventions are already in use.
3. **Sort uncertainty by impact.** Resolve small choices from local conventions. Investigate important choices in the repository. Ask about choices that remain unclear and would materially change the implementation. Stop before a security-sensitive or destructive action when its requirements are unresolved.
4. **Make a focused change.** Fit the existing architecture, use SOLID principles where they make the design clearer, and avoid speculative abstractions, unnecessary dependencies, and unrelated refactors.
5. **Debug from evidence.** Inspect the failure and execution path, reproduce it when practical, and fix the cause supported by evidence rather than trying random edits.
6. **Verify and report accurately.** Run relevant checks when available and appropriate, review the diff, and distinguish what passed, failed, was skipped, or could not be checked.

The main skill stays short and links to focused references for clarification, clean code, SOLID, debugging, and verification. This keeps the everyday workflow readable while making deeper guidance available when it helps.

## How the clarification protocol works

Clarivo is designed to ask fewer, better questions. It distinguishes three kinds of uncertainty:

| Situation | Examples | Agent behavior |
| --- | --- | --- |
| **Low risk** | A local variable name, existing formatting, or a pattern already used nearby | Follow the project convention and continue. Mention an assumption only when it matters to the result. |
| **Important** | A new dependency, a choice between architectures, an API contract, or how data should be stored | Inspect the repository and documentation first. Ask a focused question only if a material choice remains unresolved. |
| **Blocking** | Conflicting business rules, missing security requirements, or an unclear destructive database operation | Stop the affected action. Explain the evidence and possible consequence, then ask for the decision needed to continue safely. |

An uncertainty in one part of a task does not automatically block unrelated work. The agent can continue safe, independent investigation while waiting for an answer. It should not repeat questions the developer already answered or ask for details available in the project.

## How this helps deliver the intended result

Clarivo’s principles are tied to concrete work habits:

- **Fewer invented requirements:** the agent looks for acceptance criteria and project evidence, then calls out consequential unknowns instead of silently deciding business behavior.
- **Fewer unnecessary interruptions:** repository inspection comes before questions, and low-risk choices use established conventions.
- **Changes that fit the project:** reading surrounding implementations and tests helps the agent preserve architecture, style, and existing behavior.
- **Less overengineering:** design guidance favors the smallest maintainable change and treats SOLID as a set of useful principles, not a requirement to add layers.
- **More useful debugging:** inspecting logs, errors, and the path to failure helps distinguish a root cause from an unrelated symptom.
- **More trustworthy completion reports:** the agent is instructed to run relevant checks and say exactly what it did. This makes unverified work visible for review.

These practices can improve an agent’s process, but they cannot guarantee that every requirement is understood, every defect is found, or every check is sufficient. Review the output, especially for changes with security, data, or production impact.

## Examples

### Authentication request with missing requirements

**Request:** “Add login to the app.”

**Clarivo-guided response:** The agent first checks for existing identity flows, user models, dependencies, and session conventions. If the project does not answer which identity provider and session behavior to use, it asks about those decisions before implementing them. It can still inspect the surrounding account flow while the developer decides.

**Why:** Provider choice and session handling affect security and architecture. Guessing could produce a working-looking feature that does not meet the real requirement.

### A small, well-defined change

**Request:** “Add `GET /health`, returning HTTP 200 and `{\"status\":\"ok\"}`. Add a route test. Do not add dependencies.”

**Clarivo-guided response:** The agent checks how routes and tests are structured, follows those conventions, implements the stated behavior, runs the relevant test, and reports the result. It does not ask the developer to choose a handler variable name.

**Why:** The requirement is specific and the remaining details are low risk or answerable from the repository.

### A potentially destructive data change

**Request:** “Remove inactive accounts from production.”

**Clarivo-guided response:** The agent checks the schema and the project’s retention and migration practices. If “inactive” and the deletion policy are not defined, it does not invent a cutoff or run a destructive operation. It explains the missing decisions and asks for the definition and approved safety plan.

**Why:** A mistaken interpretation could permanently remove customer data.

More examples are in [`examples/`](examples/), and the ten-scenario manual evaluation set is in [`tests/evaluation.md`](tests/evaluation.md).

## Installation

### Install from a Claude Code session

Open Claude Code in your terminal and enter these commands in the interactive prompt:

```text
/plugin marketplace add nihalmachhi/Clarivo
/plugin install engineering-discipline@clarivo
```

The repository’s marketplace is named `clarivo`. The plugin is named `engineering-discipline`, so its install identifier is `engineering-discipline@clarivo`. The skill is available after installation; for an explicit invocation, use `/engineering-discipline:engineering-discipline`. Claude may also load it automatically when a task matches its description.

### Install from your terminal without opening a session

If Claude Code CLI is installed, you can install from PowerShell, Command Prompt, or a shell:

```sh
claude plugin marketplace add nihalmachhi/Clarivo
claude plugin install engineering-discipline@clarivo --scope user
```

`user` makes the plugin available across your Claude Code projects. To install it only for the current project, run the install command with `--scope project` instead. Start a new Claude Code session after installation, or run `/reload-plugins` inside an open session.

### Install only the skill

If you prefer not to add the full plugin, copy the `skills/engineering-discipline/` directory into either location:

- **For your user account:** `~/.claude/skills/engineering-discipline/`
- **For a project:** `.claude/skills/engineering-discipline/`

Keep `SKILL.md` and its `references/` directory together. Claude Code discovers skills in these directories. Check the [Claude Code skills documentation](https://code.claude.com/docs/en/skills) for current details.

Plugin installation and marketplace options are described in the [Claude Code plugin installation documentation](https://code.claude.com/docs/en/plugins/install).

## Using Clarivo

After installation, describe your task in Claude Code as usual. The skill’s description tells Claude when the guidance is relevant, including implementation, bug fixing, architecture decisions, and verification. If installed as a plugin, you can invoke `/engineering-discipline:engineering-discipline` explicitly. If installed as a standalone skill, its invocation name is `/engineering-discipline`.

You do not need to write a special prompt. Clear acceptance criteria are helpful when you have them. If an important decision is still needed, Clarivo should explain why it matters and ask for that decision. If the repository already answers it, the agent should use that evidence and continue.

## What is included

```text
.claude-plugin/                         Claude Code plugin and marketplace manifests
assets/                                 Small SVG brand mark
examples/                               Worked examples of the guidance
skills/engineering-discipline/SKILL.md  Main installable skill
skills/engineering-discipline/references/  Focused engineering guidance
tests/evaluation.md                     Manual evaluation instructions
tests/scenarios/                        Ten balanced behavior scenarios
```

The evaluation scenarios cover ambiguous authentication, complete requirements, database migrations, third-party API behavior, unexpected test failures, simple naming, architecture conflicts, destructive operations, overengineering, and a feature with clear acceptance criteria. They are **manual scenarios**, not automated behavioral tests; this project does not claim automated evaluation results.

## Contributing

Contributions should make the guidance more useful in real software work without turning it into a long checklist for every small change. Please keep the instructions consistent with the skill’s core balance: investigate first, proceed on low-risk details, and ask only when unresolved uncertainty has meaningful impact.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the contribution and review checklist. If a behavior changes, consider adding or updating a manual scenario that checks for both excessive questioning and unsupported assumptions.

## Limitations

Clarivo is instructional text loaded into an AI coding agent’s context. How well it is followed depends on the model, available context and tools, and any other instructions in the project. It does not enforce a policy in code, provide a security review, replace tests, or guarantee correct or safe changes. Developers should review consequential decisions and validate behavior in their own environment.

## License

Clarivo is available under the MIT License. See [`LICENSE`](LICENSE).
