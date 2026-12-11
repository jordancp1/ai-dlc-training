# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested data model flow design result. The skill decomposes the target into stable records, produces entity and data-flow design with lineage, trust boundaries, retention, and validation, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `DAT-MOD-FLO-DES INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates entity and data-flow design with lineage, trust boundaries, retention, and validation from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `DAT-MOD-FLO-DES COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires entity and data-flow design with lineage, trust boundaries, retention, and validation.

## Trigger counter-example

Do not use the skill when no requested output depends on data model flow design and a current validated result remains unchanged.
