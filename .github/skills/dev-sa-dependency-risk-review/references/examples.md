# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested dependency risk review result. The skill decomposes the target into stable records, produces dependency inventory with version, provenance, vulnerability/license/maintenance risk, and action, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `DEP-RIS-REV INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates dependency inventory with version, provenance, vulnerability/license/maintenance risk, and action from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `DEP-RIS-REV COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires dependency inventory with version, provenance, vulnerability/license/maintenance risk, and action.

## Trigger counter-example

Do not use the skill when no requested output depends on dependency risk review and a current validated result remains unchanged.
