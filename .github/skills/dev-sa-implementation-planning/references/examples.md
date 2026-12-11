# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested implementation planning result. The skill decomposes the target into stable records, produces ordered implementation work items with scope, dependencies, acceptance evidence, owners, and gates, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `IMP-PLA INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates ordered implementation work items with scope, dependencies, acceptance evidence, owners, and gates from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `IMP-PLA COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires ordered implementation work items with scope, dependencies, acceptance evidence, owners, and gates.

## Trigger counter-example

Do not use the skill when no requested output depends on implementation planning and a current validated result remains unchanged.
