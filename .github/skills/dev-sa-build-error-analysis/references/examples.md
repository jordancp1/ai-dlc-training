# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested build error analysis result. The skill decomposes the target into stable records, produces reproducible build failure record with environment, evidence, hypotheses, tests, and resolution, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `BUI-ERR-ANA INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates reproducible build failure record with environment, evidence, hypotheses, tests, and resolution from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `BUI-ERR-ANA COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires reproducible build failure record with environment, evidence, hypotheses, tests, and resolution.

## Trigger counter-example

Do not use the skill when no requested output depends on build error analysis and a current validated result remains unchanged.
