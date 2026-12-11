# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested review finding dedup result. The skill decomposes the target into stable records, produces canonical finding set with duplicate links, merge evidence, retained severity, and provenance, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `REV-FIN-DED INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates canonical finding set with duplicate links, merge evidence, retained severity, and provenance from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `REV-FIN-DED COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires canonical finding set with duplicate links, merge evidence, retained severity, and provenance.

## Trigger counter-example

Do not use the skill when no requested output depends on review finding dedup and a current validated result remains unchanged.
