# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested dependency api validation result. The skill decomposes the target into stable records, produces dependency/API compatibility checks with versions, contracts, evidence, and blockers, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `DEP-API-VAL INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates dependency/API compatibility checks with versions, contracts, evidence, and blockers from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `DEP-API-VAL COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires dependency/API compatibility checks with versions, contracts, evidence, and blockers.

## Trigger counter-example

Do not use the skill when no requested output depends on dependency api validation and a current validated result remains unchanged.
