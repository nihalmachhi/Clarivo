# Verification and reporting

Choose checks that cover the changed behavior: targeted tests first, then relevant broader tests, lint, formatting, or type checks available in the repository. Do not install dependencies or alter project setup just to make a check appear green without a sound reason.

Review the final diff for scope, consistency, edge cases, and accidental generated or sensitive files. If checks cannot run, say why. Distinguish checks that passed, failed, were skipped, or were not available. A passing test suite is evidence, not proof of perfect behavior.
