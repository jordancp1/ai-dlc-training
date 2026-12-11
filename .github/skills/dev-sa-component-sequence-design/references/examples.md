# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested component sequence design result. The skill decomposes the target into stable records, produces component-responsibility map plus ordered interaction sequences, protocols, failure paths, and traceability checks, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `COM-SEQ-DES INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates component-responsibility map plus ordered interaction sequences, protocols, failure paths, and traceability checks from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `COM-SEQ-DES COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires component-responsibility map plus ordered interaction sequences, protocols, failure paths, and traceability checks.

## Trigger counter-example

Do not use the skill when no requested output depends on component sequence design and a current validated result remains unchanged.
