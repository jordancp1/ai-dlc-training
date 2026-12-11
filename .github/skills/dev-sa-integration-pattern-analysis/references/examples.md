# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested integration pattern analysis result. The skill decomposes the target into stable records, produces constraint-backed pattern options, trade-offs, recommendation classification, and approval status, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `INT-PAT-ANA INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates constraint-backed pattern options, trade-offs, recommendation classification, and approval status from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `INT-PAT-ANA COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires constraint-backed pattern options, trade-offs, recommendation classification, and approval status.

## Trigger counter-example

Do not use the skill when no requested output depends on integration pattern analysis and a current validated result remains unchanged.
