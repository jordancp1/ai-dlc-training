# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested architecture risk review result. The skill decomposes the target into stable records, produces architecture risk register with likelihood/impact evidence, controls, owner, and residual risk, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `ARC-RIS-REV INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates architecture risk register with likelihood/impact evidence, controls, owner, and residual risk from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `ARC-RIS-REV COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires architecture risk register with likelihood/impact evidence, controls, owner, and residual risk.

## Trigger counter-example

Do not use the skill when no requested output depends on architecture risk review and a current validated result remains unchanged.
