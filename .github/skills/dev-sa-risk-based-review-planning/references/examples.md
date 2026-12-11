# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested risk based review planning result. The skill decomposes the target into stable records, produces PR risk classification and required-review/check plan with evidence and completion gates, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `RIS-BAS-REV-PLA INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates PR risk classification and required-review/check plan with evidence and completion gates from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `RIS-BAS-REV-PLA COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires PR risk classification and required-review/check plan with evidence and completion gates.

## Trigger counter-example

Do not use the skill when no requested output depends on risk based review planning and a current validated result remains unchanged.
