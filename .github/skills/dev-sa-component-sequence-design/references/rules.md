# Component Sequence Design Rules

1. IF the trigger in `SKILL.md` is not met, THEN do not execute this skill.
2. IF a result statement is asserted as fact, THEN cite the exact source ID/location and authority basis.
3. IF any mandatory element of component-responsibility map plus ordered interaction sequences, protocols, failure paths, and traceability checks is absent, THEN record it as `UNKNOWN` with impact and owner when known.
4. IF applicable sources disagree, THEN preserve each claim, mark `CONFLICT`, and do not select a winner without a precedence rule or authorized decision.
5. IF the skill introduces an interpretation, recommendation, or change not directly supported by evidence, THEN label it `ASSUMPTION`, `HYPOTHESIS`, or `PROPOSAL` as applicable.
6. IF a result or action is owned outside `02-design-architecture`, THEN retain its traceability and create a handoff instead of executing it.
7. IF a proposed action changes an approved baseline or is high impact, THEN stop at the proposal until explicit approval is recorded.
8. IF every mandatory field and validation check passes, THEN return `COM-SEQ-DES COMPLETE`; otherwise return `COM-SEQ-DES INCOMPLETE` or `COM-SEQ-DES BLOCKED` according to the missing precondition.
9. IF a domain term is repeated or controls a classification, threshold, or decision, THEN use one cited canonical definition or define it once in the output; IF no supported definition is available, THEN mark it `UNKNOWN`.

## Rule examples

| Rule | Correct application | Counter-example |
|---|---|---|
| 1 | Run only when the named result or gate requires this capability. | Run it for every related task. |
| 2 | Link a confirmed row to `SRC-001 §2`. | Cite only “existing documentation.” |
| 3 | Record an absent domain value as `UNKNOWN`. | Fill it with a typical value. |
| 4 | Preserve two incompatible claims and route resolution. | Choose the preferred source silently. |
| 5 | Mark a recommended addition `PROPOSAL`. | Present it as confirmed. |
| 6 | Create a handoff for out-of-stage execution. | Perform it inside this skill. |
| 7 | Hold a baseline change pending `APR-001`. | Apply it before approval. |
| 8 | Return incomplete when a mandatory check fails. | Report complete because most checks pass. |
| 9 | Cite one project definition for a repeated domain term. | Use different meanings for the term in separate rows. |
