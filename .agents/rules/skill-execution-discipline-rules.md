# Skill Execution-Discipline Rules

Canonical block embedded verbatim in every skill that writes, edits, or proposes code. Each skill carries its own copy so the rule travels on independent install (plugins cannot reference files outside their own directory). The `scripts/sync_writing_rules.py` script propagates canonical changes.

## Canonical block

The block below — including the two HTML-comment markers — is inserted verbatim into each declared SKILL.md, placed immediately after the H1 title and before any other `##` section. The `## Important` header follows the canonical guidance on placement of critical instructions for maximum adherence.

```markdown
<!-- canonical:execution-discipline:start -->
## Important — Engineering discipline

Apply these rules when writing, editing, or proposing code.

- Solve the accepted problem with the smallest complete change. Reuse existing mechanisms; preserve unrelated work. Validate external inputs and real failure states.
- Read the affected implementation, callers, and shared utilities before editing. Ground code claims in inspected evidence.
- Implement the general behavior. Tests must distinguish correct behavior from the defect; never hard-code to fixtures or preserve a demonstrably wrong test.
- Carry scope, corrections, and existing authorization through handoffs. Run applicable required checks; repeat them only for changed behavior or unresolved failures.
<!-- canonical:execution-discipline:end -->
```

## Why this is a separate canonical block

Writing rules (`skill-prose-rules.md`) govern *style* of the prose a skill emits. Label hygiene (`skill-label-hygiene-rules.md`) governs *vocabulary leakage* into shipped artifacts. Execution discipline governs *how the skill does the work* — scope creep, test-gaming, and ungrounded claims about code. Different concern, different declared scope (code-producing skills only), different failure modes. Co-located in adjacent canonical blocks; never merged.

## Declared execution-discipline skills

The sync script reads this list:

- award-design
- code-ultrareview
- frontend-dev

Scope rule — skills that write, edit, or propose code (implementation, review, applied fixes). Skills whose primary output is a per-project content artifact (BRAND-VOICE.md, CLAUDE.md, README.md, TRACK.md, agent config, a forge planning file) or a short tooling status report are deliberately excluded. award-design directs the design, proposes technical implementation in its build ladder and reviews the result; frontend-dev implements the chunks. The block applies to those technical proposals and reviews without making award-design the builder.

## Excluded skills (with reason)

- forge — thinking-only; never implements. Overengineering is already governed by its three-tier Decide, source grounding by its triangulation discipline.
- design-system — governs DESIGN.md tokens; tooling/status output, not code.
- brand-voice — emits BRAND-VOICE.md (per-project content artifact), not code.
- write-clear-readme — emits README.md (per-project content artifact), not code.
- suno-produce — emits TRACK.md / ALBUM.md (per-project content artifact), not code.
- notion — routes to MCP/CLI and emits a short status report, not code.
- humanize-en — text scrubber; different scope entirely.
- apex: its steps state the same discipline (reuse first, smallest change, tests seen failing, scope kept), measured as a whole; the block would repeat it.

## Rules for skill authors

- Insert the Canonical block (markers included) immediately after the SKILL.md H1 title. With the adversarial-verification, label-hygiene, and writing-rules blocks also present, the natural order — produced by `scripts/sync_writing_rules.py` — places adversarial-verification closest to H1, then execution-discipline, label-hygiene, writing-rules.
- The HTML-comment markers must remain unchanged — they are the extraction contract for `scripts/sync_writing_rules.py`.
- Never inject personal paths or brand-voice paths into the canonical block.
- Run `scripts/sync_writing_rules.py` after editing this file to propagate changes.
