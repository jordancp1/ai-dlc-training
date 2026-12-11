# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested performance error review result. The skill decomposes the target into stable records, produces measured performance/error findings with baseline, reproduction, impact, and confidence, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `PER-ERR-REV INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates measured performance/error findings with baseline, reproduction, impact, and confidence from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `PER-ERR-REV COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires measured performance/error findings with baseline, reproduction, impact, and confidence.

## Trigger counter-example

Do not use the skill when no requested output depends on performance error review and a current validated result remains unchanged.
