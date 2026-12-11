# Code Generation Refactoring Input

- Task/objective: required.
- Target subject ID and description: required.
- Desired consumer or gate: required.
- Source inventory: `SRC-nnn`, location, version/date, owner, authority basis, and availability; required.
- Approved baseline or decision IDs: required when relied upon; otherwise `NONE`.
- Existing code generation refactoring result: version/status/source, or `NONE`.
- Applicable policies, standards, permissions, and constraints: IDs or `NONE KNOWN`.
- Known gaps, conflicts, assumptions, proposals, and approvals: IDs/statuses or `NONE`.
- Required domain result: scoped code change mapped to requirements, repository conventions, tests, and approval gates.

IF task/objective, target subject, or desired consumer is missing, THEN mark input invalid and return `COD-GEN-REF BLOCKED`. IF all evidence is unavailable, THEN register the evidence gap and do not fabricate a result.
