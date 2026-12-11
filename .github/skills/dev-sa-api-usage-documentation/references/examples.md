# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested api usage documentation result. The skill decomposes the target into stable records, produces verified API examples, auth/prerequisites, request/response behavior, errors, and version scope, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `API-USA-DOC INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates verified API examples, auth/prerequisites, request/response behavior, errors, and version scope from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `API-USA-DOC COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires verified API examples, auth/prerequisites, request/response behavior, errors, and version scope.

## Trigger counter-example

Do not use the skill when no requested output depends on api usage documentation and a current validated result remains unchanged.
