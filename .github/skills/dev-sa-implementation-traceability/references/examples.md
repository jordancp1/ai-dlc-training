# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested implementation traceability result. The skill decomposes the target into stable records, produces story-to-change-to-test evidence matrix with missing links and completion status, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `IMP-TRA INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates story-to-change-to-test evidence matrix with missing links and completion status from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `IMP-TRA COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires story-to-change-to-test evidence matrix with missing links and completion status.

## Trigger counter-example

Do not use the skill when no requested output depends on implementation traceability and a current validated result remains unchanged.
