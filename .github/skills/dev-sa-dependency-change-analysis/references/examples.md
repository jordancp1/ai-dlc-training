# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested dependency change analysis result. The skill decomposes the target into stable records, produces dependency-change impact map with consumers, risks, sequencing, approvals, and validation, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `DEP-CHA-ANA INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates dependency-change impact map with consumers, risks, sequencing, approvals, and validation from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `DEP-CHA-ANA COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires dependency-change impact map with consumers, risks, sequencing, approvals, and validation.

## Trigger counter-example

Do not use the skill when no requested output depends on dependency change analysis and a current validated result remains unchanged.
