# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested architecture context analysis result. The skill decomposes the target into stable records, produces system context, actors, boundaries, dependencies, constraints, and evidence map, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `ARC-CON-ANA INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates system context, actors, boundaries, dependencies, constraints, and evidence map from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `ARC-CON-ANA COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires system context, actors, boundaries, dependencies, constraints, and evidence map.

## Trigger counter-example

Do not use the skill when no requested output depends on architecture context analysis and a current validated result remains unchanged.
