# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested code generation refactoring result. The skill decomposes the target into stable records, produces scoped code change mapped to requirements, repository conventions, tests, and approval gates, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `COD-GEN-REF INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates scoped code change mapped to requirements, repository conventions, tests, and approval gates from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `COD-GEN-REF COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires scoped code change mapped to requirements, repository conventions, tests, and approval gates.

## Trigger counter-example

Do not use the skill when no requested output depends on code generation refactoring and a current validated result remains unchanged.
