 <div align="center">

# Clarivo

### Clarity before code.

An engineering discipline skill for AI coding agents.

[![Claude Code](https://img.shields.io/badge/Claude_Code-Plugin-d97757?style=flat-square)](https://code.claude.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/nihalmachhi/Clarivo?style=flat-square)](https://github.com/nihalmachhi/Clarivo/stargazers)

<br />

**Understand first. Make deliberate decisions. Then write code.**

<br />

```bash
claude plugin marketplace add nihalmachhi/Clarivo
claude plugin install engineering-discipline@clarivo --scope user
```

<br />

[Installation](#installation) · [How It Works](#how-it-works) · [Examples](#examples) · [Contributing](#contributing)

</div>

---

## What is Clarivo?

Clarivo is an engineering discipline skill for Claude Code that guides AI coding agents through the decisions surrounding software development — before, during, and after writing code.

It helps an agent understand the task, investigate the repository, handle uncertainty, make focused changes, debug problems, and verify its work.

Clarivo is not another code generator, testing framework, or development platform. It is a practical engineering workflow that helps an AI agent approach software development with more discipline and better judgment.

> **The central principle:** Investigate what the project can answer, use judgment for low-risk decisions, and ask when unresolved uncertainty could materially change the result.

## Why Clarivo exists

AI coding agents can write code quickly. But writing code quickly does not necessarily mean solving the right problem.

An agent might:

- Assume business requirements that were never specified.
- Introduce an architecture without understanding the existing project.
- Ignore established patterns and conventions.
- Ask questions that could have been answered by reading the codebase.
- Make unnecessary changes beyond the requested scope.
- Claim something works without actually verifying it.

The problem is not simply that agents need to ask more questions or write better code. They need to know **when to investigate, when to decide, and when to ask.**

Clarivo provides a structured approach to making those decisions.

## How it works

Clarivo guides the agent through six stages of engineering work.

| Stage | What happens | Objective |
|---|---|---|
| **01. Understand** | Identify requirements, expected behavior, constraints, and acceptance criteria. | Solve the actual problem. |
| **02. Investigate** | Explore source code, tests, documentation, configuration, and existing conventions. | Find evidence before making assumptions. |
| **03. Calibrate** | Evaluate uncertainty based on its impact and identify decisions that need clarification. | Avoid unnecessary questions and risky guesses. |
| **04. Implement** | Make the smallest maintainable change that fits the existing architecture. | Keep changes focused and predictable. |
| **05. Debug** | Trace errors, inspect execution paths, reproduce failures, and identify supported causes. | Fix root causes instead of guessing. |
| **06. Verify** | Run relevant checks, inspect the final diff, and report actual results. | Make completion transparent. |

The main skill provides the core workflow and delegates deeper guidance to focused references covering:

- Clarification and decision-making
- Clean code principles
- SOLID principles
- Debugging practices
- Verification and completion reporting

This keeps the everyday instructions concise without sacrificing depth when a task requires it.

## The clarification protocol

Not every unknown deserves a question. Clarivo evaluates uncertainty according to its potential impact on the result.

### Low risk

**Examples:** Variable names, formatting, naming conventions, or patterns already established in the repository.

**Expected behavior:**
- Follow existing project conventions.
- Make reasonable implementation decisions.
- Continue without interrupting the developer.

### Important

**Examples:** Introducing dependencies, choosing between architectures, defining API contracts, or selecting data storage strategies.

**Expected behavior:**
- Investigate the repository and relevant documentation.
- Compare existing approaches and constraints.
- Ask only when a meaningful decision remains unresolved.

### Blocking

**Examples:** Conflicting business requirements, missing security requirements, or potentially destructive production operations.

**Expected behavior:**
- Stop the affected action.
- Explain what is unclear and why it matters.
- Present the relevant evidence and ask for the necessary decision.

**An important distinction:** Uncertainty in one part of a task should not automatically stop unrelated work. The agent can continue safe, independent investigation while waiting for clarification.

## What makes Clarivo useful?

| Engineering problem | Clarivo's approach |
|---|---|
| Invented requirements | Investigate acceptance criteria and project evidence first. |
| Too many clarification questions | Resolve low-risk details through existing conventions. |
| Changes that don't fit the codebase | Inspect nearby implementations, architecture, and tests. |
| Unnecessary complexity | Prefer focused solutions over speculative abstractions. |
| Random debugging attempts | Follow errors and execution paths to identify causes. |
| Unverified completion claims | Report exactly which checks were executed and their results. |

These practices improve the development process, but they cannot guarantee that every requirement is understood or every defect is discovered. Human review remains important, particularly for security, data, and production changes.

## Examples

### 1. Authentication with missing requirements

**Developer request**

> Add login to the application.

**Without a disciplined workflow**

An agent might immediately introduce an authentication library, choose an identity provider, and implement a session system without understanding the application's requirements.

**With Clarivo**

The agent investigates:

- Existing user models and account flows.
- Authentication dependencies and existing integrations.
- Session management conventions.
- Relevant security and project documentation.

If the repository does not establish the identity provider or required session behavior, the agent asks for clarification before implementing those decisions.

**Why it matters:** Authentication choices affect security, architecture, and user experience. Guessing could produce a technically functional but unsuitable implementation.

---

### 2. A clearly specified change

**Developer request**

> Add `GET /health`, returning HTTP 200 and `{"status":"ok"}`. Add a route test. Do not add dependencies.

**With Clarivo**

The agent:

1. Checks the existing route structure.
2. Reads the relevant test patterns.
3. Implements the endpoint.
4. Adds the requested test.
5. Runs the relevant checks.
6. Reports the actual results.

It does not interrupt the developer to ask about handler names or other details already determined by the project.

**Why it matters:** The requirements are clear. Remaining implementation details are low risk and can be resolved through existing conventions.

---

### 3. A potentially destructive operation

**Developer request**

> Remove inactive accounts from production.

**With Clarivo**

The agent investigates the database schema, retention policies, and existing migration practices.

If the definition of inactive accounts, deletion policy, or approved execution procedure is missing, it does not invent one or execute the deletion.

Instead, it explains the missing decisions and requests the necessary approval and safety requirements.

**Why it matters:** A wrong assumption could permanently destroy customer data.

More worked examples are available in [`examples/`](examples/).

The project also includes a [10-scenario manual evaluation set](tests/evaluation.md) covering common engineering situations.

## Installation

### Prerequisites

- [Claude Code](https://code.claude.com/)
- Claude Code CLI installed and available in your terminal.

### Option 1: Install for your user account

The recommended installation. Makes Clarivo available across your Claude Code projects.

```bash
claude plugin marketplace add nihalmachhi/Clarivo
claude plugin install engineering-discipline@clarivo --scope user
```

### Option 2: Install for a specific project

Run these commands from your project directory:

```bash
claude plugin marketplace add nihalmachhi/Clarivo
claude plugin install engineering-discipline@clarivo --scope project
```

This installs the plugin at the project level.

### Option 3: Install from Claude Code

Open Claude Code and run:

```text
/plugin marketplace add nihalmachhi/Clarivo
/plugin install engineering-discipline@clarivo
```

### Reload the plugin

After installation, start a new Claude Code session.

For an existing session, reload plugins using:

```text
/reload-plugins
```

### Standalone skill installation

You can also install the skill without installing the complete plugin.

Copy the `skills/engineering-discipline/` directory into one of these locations:

| Scope | Installation directory |
|---|---|
| User | `~/.claude/skills/engineering-discipline/` |
| Project | `.claude/skills/engineering-discipline/` |

Keep `SKILL.md` and the `references/` directory together.

The standalone skill can be invoked using:

```text
/engineering-discipline
```

### Invocation

The plugin skill can be explicitly invoked using:

```text
/engineering-discipline:engineering-discipline
```

Claude Code can also automatically load the skill when a task matches its description.

For more information, see the official documentation:

- [Claude Code Skills](https://code.claude.com/docs/en/skills)
- [Claude Code Plugin Installation](https://code.claude.com/docs/en/plugins/install)

## Using Clarivo

Once installed, work with Claude Code as you normally would.

You do not need to write a special prompt or follow a separate command workflow.

Simply describe what you want to build, fix, or improve.

Clarivo guides the agent to:

1. Understand what you are asking for.
2. Investigate what the project already knows.
3. Identify decisions that genuinely need your input.
4. Implement changes that fit the codebase.
5. Verify the result before reporting completion.

You can still provide acceptance criteria, technical constraints, and implementation preferences as part of your request.

The goal is not to slow development down with additional process. It is to reduce avoidable mistakes while keeping engineering work moving.

## Project structure

```text
Clarivo/
│
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
│
├── skills/
│   └── engineering-discipline/
│       ├── SKILL.md
│       └── references/
│           ├── clarification.md
│           ├── clean-code.md
│           ├── solid.md
│           ├── debugging.md
│           └── verification.md
│
├── examples/
│
├── tests/
│   ├── evaluation.md
│   └── scenarios/
│
├── assets/
│
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

### Evaluation scenarios

Clarivo includes ten manual scenarios designed to evaluate how the skill handles:

- Ambiguous authentication requirements
- Complete implementation requirements
- Database migrations
- Third-party API behavior
- Unexpected test failures
- Simple implementation decisions
- Architecture conflicts
- Destructive operations
- Overengineering
- Clear acceptance criteria

These are manual behavioral evaluation scenarios, not automated tests or independently verified performance benchmarks.

## Contributing

Contributions are welcome.

Clarivo is intended to remain practical, focused, and useful during real software development.

When contributing, keep these principles in mind:

- Investigate before introducing new assumptions.
- Avoid turning simple tasks into lengthy checklists.
- Prefer practical engineering guidance over abstract rules.
- Keep references focused and easy to understand.
- Consider both excessive questioning and unsupported assumptions when changing agent behavior.

For contribution guidelines and the review checklist, see [`CONTRIBUTING.md`](CONTRIBUTING.md).

For behavioral changes, consider adding or updating a manual evaluation scenario.

## Limitations

Clarivo is a set of instructions loaded into an AI coding agent's context.

Its effectiveness depends on the model, available tools, repository context, and other project instructions.

It does not:

- Enforce engineering policies programmatically.
- Guarantee correct implementation decisions.
- Replace automated testing or code review.
- Perform a complete security audit.
- Guarantee that every defect or requirement will be identified.

Developers should independently review consequential changes and validate behavior in their own environments.

## License

Clarivo is open source and available under the [MIT License](LICENSE).

---

<div align="center">

**Clarivo**

*Clarity before code.*

Built to encourage better engineering decisions, one task at a time.

[GitHub Repository](https://github.com/nihalmachhi/Clarivo)

</div>
