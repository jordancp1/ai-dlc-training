# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested api contract design result. The skill decomposes the target into stable records, produces operation/schema/error/auth/versioning contract with compatibility and validation results, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `API-CON-DES INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates operation/schema/error/auth/versioning contract with compatibility and validation results from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `API-CON-DES COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires operation/schema/error/auth/versioning contract with compatibility and validation results.

## Trigger counter-example

Do not use the skill when no requested output depends on api contract design and a current validated result remains unchanged.
