# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested repository impact analysis result. The skill decomposes the target into stable records, produces file/module/contract impact map with evidence, risk, and affected tests/docs, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `REP-IMP-ANA INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates file/module/contract impact map with evidence, risk, and affected tests/docs from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `REP-IMP-ANA COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires file/module/contract impact map with evidence, risk, and affected tests/docs.

## Trigger counter-example

Do not use the skill when no requested output depends on repository impact analysis and a current validated result remains unchanged.
