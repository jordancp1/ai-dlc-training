# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested architecture option tradeoff result. The skill decomposes the target into stable records, produces option comparison against weighted requirements/constraints with assumptions and decision gate, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `ARC-OPT-TRA INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates option comparison against weighted requirements/constraints with assumptions and decision gate from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `ARC-OPT-TRA COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires option comparison against weighted requirements/constraints with assumptions and decision gate.

## Trigger counter-example

Do not use the skill when no requested output depends on architecture option tradeoff and a current validated result remains unchanged.
