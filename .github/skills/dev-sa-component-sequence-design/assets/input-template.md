# Component Sequence Design Input

- Task/objective: required.
- Target subject ID and description: required.
- Desired consumer or gate: required.
- Source inventory: `SRC-nnn`, location, version/date, owner, authority basis, and availability; required.
- Approved baseline or decision IDs: required when relied upon; otherwise `NONE`.
- Existing component sequence design result: version/status/source, or `NONE`.
- Applicable policies, standards, permissions, and constraints: IDs or `NONE KNOWN`.
- Known gaps, conflicts, assumptions, proposals, and approvals: IDs/statuses or `NONE`.
- Required domain result: component-responsibility map plus ordered interaction sequences, protocols, failure paths, and traceability checks.

IF task/objective, target subject, or desired consumer is missing, THEN mark input invalid and return `COM-SEQ-DES BLOCKED`. IF all evidence is unavailable, THEN register the evidence gap and do not fabricate a result.
