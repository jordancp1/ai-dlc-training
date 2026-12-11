# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested troubleshooting documentation result. The skill decomposes the target into stable records, produces symptom/diagnostic/remediation guide with evidence, safety gates, and validation, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `TRO-DOC INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates symptom/diagnostic/remediation guide with evidence, safety gates, and validation from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `TRO-DOC COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires symptom/diagnostic/remediation guide with evidence, safety gates, and validation.

## Trigger counter-example

Do not use the skill when no requested output depends on troubleshooting documentation and a current validated result remains unchanged.
