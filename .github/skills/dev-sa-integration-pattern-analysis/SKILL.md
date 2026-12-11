---
name: dev-sa-integration-pattern-analysis
description: Perform integration pattern analysis using identified evidence and controlled outcomes. Use when the requested 02-design-architecture result or an applicable gate explicitly requires integration pattern analysis, or a downstream selected skill lacks constraint-backed pattern options, trade-offs, recommendation classification, and approval status.
---

# Integration Pattern Analysis

## Purpose

Produce constraint-backed pattern options, trade-offs, recommendation classification, and approval status. This skill may analyze or create only that result within the parent agent's mission; it does not approve its own proposals or perform out-of-stage work.

## Domain-term rule

Use the applicable organization standard as the canonical definition source for domain terms in the required result. IF a term is used more than once or controls a decision and no cited definition exists, THEN define it once in the output before use or record it as `UNKNOWN`; do not create competing local definitions.

## Trigger and non-trigger

Use when the requested 02-design-architecture result or an applicable gate explicitly requires integration pattern analysis, or a downstream selected skill lacks constraint-backed pattern options, trade-offs, recommendation classification, and approval status.

Do not use merely because the task mentions a related subject. Do not rerun when a current validated result already exists, its sources and baseline are unchanged, and no requested output depends on reassessment.

## Inputs

Required: task/objective, target subject ID, desired consumer or gate, source inventory with authority basis, and applicable approved baseline or an explicit `NONE`.

Conditional: policies, standards, constraints, prior decisions, approvals, and existing integration pattern analysis artifacts when applicable.

## Preconditions and escalation

IF task/objective, target subject, or desired consumer is missing, THEN return `INT-PAT-ANA BLOCKED`. IF evidence needed for a mandatory domain field is missing or conflicting, THEN register the item as `UNKNOWN` or `CONFLICT`, continue only unaffected analysis, and return `INT-PAT-ANA INCOMPLETE`.

## Workflow

1. Normalize inputs with `assets/input-template.md`; assign stable source and target IDs.
2. Confirm the trigger, stage ownership, applicable baseline, source authority, and required policies.
3. Decompose the target into independently verifiable records needed for constraint-backed pattern options, trade-offs, recommendation classification, and approval status.
4. Apply `references/rules.md`; preserve source wording and distinguish facts, assumptions, proposals, hypotheses, conflicts, and unknowns.
5. Populate every required domain field. Create a gap for each missing value and state its downstream impact and owner when known.
6. Identify approvals and out-of-stage handoffs; do not execute an unapproved high-impact change.
7. Format the result with `assets/output-template.md` and retain traceability among targets, sources, decisions, and actions.
8. Run the validation checklist and return the controlled disposition.

## Validation checklist

- Every result row has a stable ID, target, domain detail, classification, provenance or evidence gap, and status.
- The output explicitly covers: constraint-backed pattern options, trade-offs, recommendation classification, and approval status.
- Every conflict, unknown, assumption, and proposal has impact and owner when known.
- Every selected decision or action has authority evidence; high-impact actions have approval and confirmation.
- Every repeated or decision-controlling domain term has one cited or explicit definition.
- Return `INT-PAT-ANA COMPLETE` only when all mandatory checks pass; otherwise return `INT-PAT-ANA INCOMPLETE` or `INT-PAT-ANA BLOCKED`.

## Example

For target `TGT-001`, sources `SRC-001` and `SRC-002` support the required integration pattern analysis fields. The output records constraint-backed pattern options, trade-offs, recommendation classification, and approval status, links every confirmed entry to a source, registers missing evidence, and returns the checklist-derived disposition.

## Counter-example

Generate a plausible integration pattern analysis result without source IDs, omit missing fields, and label it complete.

**Trigger example:** Select this skill when a requested artifact or named gate explicitly requires constraint-backed pattern options, trade-offs, recommendation classification, and approval status.

**Trigger counter-example:** Do not select it solely because integration pattern analysis is adjacent to the task's subject.

## Resources

- `references/rules.md`
- `references/examples.md`
- `assets/input-template.md`
- `assets/output-template.md`
