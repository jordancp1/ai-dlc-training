# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested threat modeling result. The skill decomposes the target into stable records, produces asset/trust-boundary/threat/control register with evidence, risk, owner, and residual status, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `THR-MOD INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates asset/trust-boundary/threat/control register with evidence, risk, owner, and residual status from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `THR-MOD COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires asset/trust-boundary/threat/control register with evidence, risk, owner, and residual status.

## Trigger counter-example

Do not use the skill when no requested output depends on threat modeling and a current validated result remains unchanged.
