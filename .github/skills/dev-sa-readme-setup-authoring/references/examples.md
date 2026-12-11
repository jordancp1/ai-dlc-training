# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested readme setup authoring result. The skill decomposes the target into stable records, produces verified setup/run instructions mapped to code/config evidence and tested command outcomes, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `REA-SET-AUT INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates verified setup/run instructions mapped to code/config evidence and tested command outcomes from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `REA-SET-AUT COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires verified setup/run instructions mapped to code/config evidence and tested command outcomes.

## Trigger counter-example

Do not use the skill when no requested output depends on readme setup authoring and a current validated result remains unchanged.
