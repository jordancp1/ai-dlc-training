# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested migration config documentation result. The skill decomposes the target into stable records, produces versioned migration/config procedure with prerequisites, rollback, evidence, and checks, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `MIG-CON-DOC INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates versioned migration/config procedure with prerequisites, rollback, evidence, and checks from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `MIG-CON-DOC COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires versioned migration/config procedure with prerequisites, rollback, evidence, and checks.

## Trigger counter-example

Do not use the skill when no requested output depends on migration config documentation and a current validated result remains unchanged.
