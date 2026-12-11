# Worked Examples

## Correct

Input identifies task `TASK-001`, target `TGT-001`, authoritative source `SRC-001`, and the requested privacy data classification result. The skill decomposes the target into stable records, produces data-element classification and processing-purpose matrix with policy basis and gaps, cites `SRC-001` for confirmed entries, labels an unsupported recommendation `PROPOSAL`, registers one missing field as `UNKNOWN`, and returns `PRI-DAT-CLA INCOMPLETE` until the gap is resolved.

## Counter-example

The skill creates data-element classification and processing-purpose matrix with policy basis and gaps from general knowledge, supplies missing values without labels, chooses between conflicting sources, and returns `PRI-DAT-CLA COMPLETE`. This violates rules 2 through 5 and 8.

## Trigger example

Use the skill when the requested artifact or an applicable gate explicitly requires data-element classification and processing-purpose matrix with policy basis and gaps.

## Trigger counter-example

Do not use the skill when no requested output depends on privacy data classification and a current validated result remains unchanged.
