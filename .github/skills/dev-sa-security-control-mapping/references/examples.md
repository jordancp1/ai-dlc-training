# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested security control mapping result. The skill decomposes the target into stable records, produces requirement/threat-to-control mapping with implementation owner, evidence, and coverage gaps, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `SEC-CON-MAP INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates requirement/threat-to-control mapping with implementation owner, evidence, and coverage gaps from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `SEC-CON-MAP COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires requirement/threat-to-control mapping with implementation owner, evidence, and coverage gaps.

## Trigger counter-example

Do not use the skill when no requested output depends on security control mapping and a current validated result remains unchanged.
