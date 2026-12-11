# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested pr context diff analysis result. The skill decomposes the target into stable records, produces change-intent and diff impact map with touched contracts, consumers, risks, and unknowns, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `PR-CON-DIF-ANA INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates change-intent and diff impact map with touched contracts, consumers, risks, and unknowns from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `PR-CON-DIF-ANA COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires change-intent and diff impact map with touched contracts, consumers, risks, and unknowns.

## Trigger counter-example

Do not use the skill when no requested output depends on pr context diff analysis and a current validated result remains unchanged.
