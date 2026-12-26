# Evidence-based debugging

1. Reproduce the reported behavior or identify the closest reliable test.
2. Read the full error, relevant logs, and the call path. Separate observed facts from hypotheses.
3. Narrow the cause with a minimal experiment, targeted inspection, or regression test.
4. Fix the underlying cause rather than suppressing the symptom.
5. Run the regression check and nearby relevant checks; inspect for side effects.
6. Report reproduction status, the cause supported by evidence, the change, and checks run.

If a failure is intermittent or cannot be reproduced, describe that limitation and avoid claiming a confirmed root cause.
