# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested interface compatibility result. The skill decomposes the target into stable records, produces provider/consumer compatibility matrix, breaking changes, migration needs, and disposition, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `INT-COM INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates provider/consumer compatibility matrix, breaking changes, migration needs, and disposition from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `INT-COM COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires provider/consumer compatibility matrix, breaking changes, migration needs, and disposition.

## Trigger counter-example

Do not use the skill when no requested output depends on interface compatibility and a current validated result remains unchanged.
