<p align="center">
  <img src="assets/clarivo-mark.svg" width="68" height="68" alt="Clarivo geometric mark">
</p>

<h1 align="center">Clarivo</h1>
<p align="center"><strong>Clarity before code.</strong><br>An engineering discipline skill for AI coding agents.</p>

Clarivo is a Claude Code skill that encourages careful requirement handling, repository-first investigation, proportionate design, evidence-based debugging, and honest verification. It is a behavioral framework, not a code generator or a guarantee of correctness.

## Why Clarivo

Coding agents can move quickly while missing a consequential requirement, overlooking an established project convention, or reporting checks they did not run. Clarivo gives the agent a practical decision protocol: answer what the repository can answer, proceed through low-risk choices, and ask only when unresolved uncertainty materially changes the work.

## How it works

The `engineering-discipline` skill activates for implementation, debugging, architecture, and verification work. It guides the agent to understand the outcome, inspect relevant project evidence, classify uncertainty, make a focused change, and report verification accurately. Detailed references cover clarification, clean code, SOLID, debugging, and verification.

### Core principles

- Never silently invent business requirements or high-impact behavior.
- Investigate the codebase before asking questions it can answer.
- Stop only the affected work when a blocking decision is unresolved.
- Keep simple changes simple; apply SOLID where it helps.
- Debug from evidence and verify before claiming success.
- Preserve project conventions and communicate limitations.

### Before and after

**Without a discipline:** “I added login using a new provider and stored tokens in local storage.”

**With Clarivo:** “I found the existing user model but no identity provider or session policy. Those choices change the security design. Which provider and session behavior should this use? I can inspect the surrounding account flow while you decide.”

## Installation

### Claude Code plugin

In Claude Code, add the marketplace and install the plugin:

```text
/plugin marketplace add nihalmachhi/Clarivo
/plugin install engineering-discipline@clarivo
```

The marketplace name is `clarivo`; the plugin name is `engineering-discipline`.

### Standalone skill

Copy `skills/engineering-discipline/` into one of Claude Code’s skill directories:

- Personal: `~/.claude/skills/engineering-discipline/`
- Project: `.claude/skills/engineering-discipline/`

Claude Code discovers skills in these locations. See the [Claude Code skills documentation](https://code.claude.com/docs/en/skills) and [plugin installation documentation](https://code.claude.com/docs/en/plugins/install) for current behavior and options.

## Usage

After installation, describe the software task normally. Claude Code loads the skill when its description matches the work. You can also explicitly invoke `/engineering-discipline` in Claude Code. Give clear acceptance criteria when you have them; Clarivo should not interrupt for decisions the project or your request already resolves.

## Repository structure

```text
.claude-plugin/       Plugin and marketplace manifests
assets/               Brand mark
examples/             Short behavior examples
skills/                Installable skill and focused references
tests/                 Manual behavioral evaluation scenarios
```

## Evaluation

The [evaluation guide](tests/evaluation.md) contains ten manual scenarios covering calibrated questions, investigation, proceeding, and verification. This repository does not claim automated behavioral test results.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Changes should keep the instructions practical, internally consistent, and balanced against both over-questioning and silent assumptions.

## Limitations

Clarivo is instructional text. Agent behavior depends on the model, context, tools, and project instructions. It cannot guarantee correct decisions, complete test coverage, or safe execution. Developers remain responsible for reviewing consequential changes.

## License

MIT. See [LICENSE](LICENSE).
