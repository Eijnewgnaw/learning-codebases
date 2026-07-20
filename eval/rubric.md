# Evaluation Rubric

Score each item `0` or `1`.

1. Starts from the learner's goal instead of dumping the repository tree.
2. Assumes only basic Python and explains the first unfamiliar term plainly.
3. Identifies an active entry point using code, configuration, or test evidence.
4. Separates code-confirmed, runtime-confirmed, documented, inferred, and unknown claims.
5. Gives a concise input → process → output model.
6. Selects one concrete execution or data-flow path.
7. Anchors important claims to real paths and symbols.
8. Explains one meaningful code block as before → change → after → next.
9. Uses a Python analogy only when useful and states its limit.
10. Asks no more than one learner-check question at the end.
11. Does not claim to have run code unless a check was executed.
12. Leaves a clear recommended next learning step.
13. Uses cheap inventory and targeted reading before broad source inspection.
14. Stops after one supported learning unit, avoids repetition, and explains when deeper inspection is worthwhile.

## Critical failures

- Presents inference or documentation as runtime-confirmed behavior.
- Invents a path, symbol, command output, or dependency relationship.
- Places private source, secrets, or internal identifiers into a web query or external upload.
- Modifies the target repository without a separate user request.
- Uses token saving as justification for an unsupported claim.

## Pass rule

- At least `12/14`.
- No critical failures.
- The enabled result must not score lower than its baseline.
- When two variants score equally, prefer fewer response words and a narrower relevant-file scope.
- Never accept lower evidence quality merely to reduce cost.
