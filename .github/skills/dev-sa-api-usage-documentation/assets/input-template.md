# Api Usage Documentation Input

- Task/objective: required.
- Target subject ID and description: required.
- Desired consumer or gate: required.
- Source inventory: `SRC-nnn`, location, version/date, owner, authority basis, and availability; required.
- Approved baseline or decision IDs: required when relied upon; otherwise `NONE`.
- Existing api usage documentation result: version/status/source, or `NONE`.
- Applicable policies, standards, permissions, and constraints: IDs or `NONE KNOWN`.
- Known gaps, conflicts, assumptions, proposals, and approvals: IDs/statuses or `NONE`.
- Required domain result: verified API examples, auth/prerequisites, request/response behavior, errors, and version scope.

IF task/objective, target subject, or desired consumer is missing, THEN mark input invalid and return `API-USA-DOC BLOCKED`. IF all evidence is unavailable, THEN register the evidence gap and do not fabricate a result.
