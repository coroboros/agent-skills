# `extract` subcommand

Ingest one or more sources, synthesise the canonical voice doc, write to disk.

## Invocation

```bash
/brand-voice extract -u https://example.com/about              # URL only
/brand-voice extract -f ~/notes/style.md                       # local MD only
/brand-voice extract -d ~/style-archive/                       # folder of MDs
/brand-voice extract -n <notion-page-id>                       # Notion via MCP
/brand-voice extract                                           # interview mode
/brand-voice extract -u https://x.com -f ./notes.md            # combined sources
/brand-voice extract -u https://x.com -o ./assets/voice.md     # custom output path
/brand-voice extract -s -u https://x.com                       # also save under ~/.agents/output/
/brand-voice extract --extends ./BRAND-VOICE.md \
                     -o ./BRAND-VOICE-FOUNDER.md               # scaffold a child voice
```

## Flags

| Flag | Meaning |
|------|---------|
| `-u <url>` | URL source — `WebFetch` direct, then a Markdown conversion with an available tool when the page is binary |
| `-n <id\|url>` | Notion page — the Notion MCP fetch tool; no MCP: export the page to Markdown and pass `-d` (authority: `references/source-resolution.md`) |
| `-d <dir>` | Directory of MD files — `Glob`, then aggregate |
| `-f <file>` | Single MD/MDX/TXT file — `Read` direct |
| `-o <path>` | Output path (default: `./BRAND-VOICE.md`) |
| `-s` | Also save a copy under `~/.agents/output/{project}/brand-voice/brand-voice-{slug}.md` for pipeline history |
| `-S` | Disable `-s` if it was set ambiently |
| `--extends <parent_path>` | Scaffold a child voice that inherits from `<parent_path>`. Pre-flight lints the parent (refuses on RED) and pre-populates `voice.extends` plus a comment block summarising parent's mergeable fields. |

If no source flag is given (and `--extends` is not used), the skill enters interview mode (8 questions per `references/interview-questions.md`).

## Workflow


### 1. Pre-flight

- If `-o <path>` is omitted, target = `./BRAND-VOICE.md` at the current working directory.
- If the target exists, abort with:
  > "`<path>` already exists. To refresh it, use `/brand-voice update`. To replace it, delete it first."
  Do not overwrite in extract mode. A requested refresh runs through `update`, which preserves manual sections and reports its validated diff under the existing authorization.
- If the parent directory of `-o` does not exist, abort with a clear `mkdir -p` suggestion.
- **`--extends <parent_path>` pre-flight** — when the flag is present:
  1. Resolve `<parent_path>` (absolute or relative to CWD).
  2. Run `python3 "$SKILL_DIR"/scripts/voice_lint.py <parent_path>`.
  3. Exit 1 (parent RED) → abort: *"Parent `<parent_path>` is RED. Fix it first."* Authors don't accidentally extend a broken parent.
  4. Exit 2 (parent missing/unreadable) → abort with the lint error.
  5. Exit 0 (GREEN/YELLOW) → proceed.

### 1b. Scaffold mode (`--extends <parent_path>`)

When `--extends` is set, synthesis is bootstrapped from the parent rather than from blank:

- The new file's frontmatter starts with `voice.name`, `voice.extends: <relpath>` (relative to `-o`'s directory), `voice.last_updated`, `voice.source: "manual"`.
- An inline YAML comment block lists the parent's contributions so the author knows what they inherit by default and where overrides slot in:

  ```yaml
  # Inherits from <parent_path>:
  #   forbidden_lexicon: 27 entries        — extend via `forbidden_lexicon`, override via `forbidden_lexicon_replace`, subtract via `forbidden_lexicon_remove`
  #   rewrite_rules: 11 entries            — add new entries by canonical rule_id, override existing (mark `override: true` to silence the warning)
  #   core_attributes: 5 entries           — required: declare attribute_id when adding
  #   contexts: 6 contexts                 — deep merge by name
  #   pronouns: declared                   — replace via `pronouns_replace` if the persona inverts the parent
  ```

- Required prose sections (1–4) are stubbed; recommended sections (5–11) are omitted with a comment *"# inherited from `<parent_path>` — declare locally to override"*.
- Other source flags (`-u`, `-n`, `-d`, `-f`) may still be combined with `--extends` to seed the child's own contributions. Sources contribute to the *child* delta, not to a re-synthesis of the parent.

### 2. Source resolution

Resolve each `-u`, `-n`, `-d`, `-f` per `references/source-resolution.md`. Aggregate into a working draft.

If zero sources, dispatch interview mode:

1. Read `references/interview-questions.md`.
2. Reuse the brief's answers; batch the consequential unanswered questions through the host's supported question tool or plain text. Identity and a concrete voice attribute or forbidden lexicon must be known; do not ask the entire bank when the source already supplies them.
3. Stitch answers into the working draft with one H2 per question.

### 3. Synthesis

Read `references/canonical-format.md` for the schema, `references/example-chanel.md` for a complete reference example.

Synthesise the working draft into the canonical format:

- **YAML frontmatter** — fill `voice.name`, `voice.source_urls`, `voice.last_updated` (today's date in ISO), `voice.source` (`extract` or `interview`). Populate `forbidden_lexicon`, `rewrite_rules` (with kebab-case `rule_id`s), `sentence_norms` (measured from the corpus when possible — see below), `forbidden_patterns`, `contexts`, `pronouns`.
- **Eleven prose sections** — write each section drawing from the working draft. For `## 10. Counter-examples`, generate 3-5 real bad rewrites showing what the rules prevent (do not skip — this section makes the doc actionable for downstream skills).

**Ground `sentence_norms` in the corpus.** Before the LLM fills `sentence_norms`, measure the aggregated source prose. Write it to a temp file and run:

```bash
python3 "$SKILL_DIR"/scripts/measure_corpus.py --as-sentence-norms /tmp/<corpus>.md
```

- A JSON object → use those `sentence_norms` verbatim. They are measured, reproducible across runs, and ordered so `voice_lint` accepts them by construction.
- `null` (corpus under the 30-sentence threshold) or a non-zero exit → keep the LLM/interview estimate. A measurement failure never aborts extraction.

Interview mode and thin single-URL extractions fall through to the estimate — there is no corpus to measure.

Apply the synthesised voice to the prose itself: the doc must pass its own filter (no marketing voice if the brand forbids it, no rule-of-three if `forbidden_patterns` lists it, etc.). The brand voice doc is its own first reader.

### 4. Lint before write

Write the synthesised content to a temp file under `/tmp/`. Run:

```bash
python3 "$SKILL_DIR"/scripts/voice_lint.py /tmp/<file>.md --target-path <output-path>
```

- Exit 0 (GREEN/YELLOW) → proceed.
- `<output-path>` is the final `-o` destination (default `./BRAND-VOICE.md`), so relative parents and cycles are checked against the candidate's final identity without touching that path.
- Exit 1 (RED) → fix the errors and re-lint. Do not write to disk with errors.
- Exit 2 (I/O) → surface the error, abort.

### 5. Source contribution summary

Print to the user before writing:

```
Source contribution summary
---------------------------
URL  https://example.com/about           → 12 rules, 24 lexicon terms, 5 attributes
File ~/notes/style.md                    → 4 rules, 8 lexicon terms, 1 context
                                            (skipped: 2 entries that conflicted with primary URL)

sentence_norms: measured (34 sentences)     # or: estimated (corpus under 30-sentence threshold)
Lint: GREEN (0 errors, 0 warnings)
File: ./BRAND-VOICE.md (231 lines, 11 sections, 11 rules, 26 forbidden lexicon)

<Authorized creation proceeds; audit/propose stops at the draft.>
```

An explicit creation request authorizes this target. Do not request another yes; a draft/audit-only request leaves it unchanged.

### 6. Write

For the authorized creation:

- `Write` to `-o <path>` (default `./BRAND-VOICE.md`).
- If `-s` is set, also `Write` to `~/.agents/output/{project}/brand-voice/brand-voice-{slug}.md` (`{slug}` = kebab of `voice.name`; `{project}` = kebab-cased basename of the git toplevel, else cwd) and report its fully-expanded absolute path.

### 7. Post-write report

```
✓ BRAND-VOICE.md created at ./BRAND-VOICE.md
  → 231 lines, 11 sections, 11 rewrite rules, 26 forbidden terms
  → Source: extract from <list of sources>

Next:
- Run `/brand-voice show --rules` to confirm the rules look right.
- Apply on a draft: `/humanize-en -f ./BRAND-VOICE.md <your-draft.md>`
- Update later: `/brand-voice update -u <new-source>`
```

## Edge cases

- **All sources fail** — abort with the list of errors. Suggest interview mode (`/brand-voice extract` with no flags) or correcting the failed sources.
- **One source fails, others succeed** — proceed with the survivors. Print the failure inline. The user can re-run later.
- **Lint returns RED on first synthesis** — fix the synthesis without bothering the user. Common cause: missing `## 10. Counter-examples` (LLM forgot to include the section). Re-synthesise.
- **Lint returns YELLOW after fix attempt** — present warnings to the user but proceed. YELLOW is acceptable per `references/schemas.md`.
- **Conflict between sources** — use explicit user corrections and designated source authority, reporting the resolution. Ask only when a material conflict remains unresolved; record the resulting decision in the doc.
- **Notion MCP not installed when `-n` is passed** — error per `references/source-resolution.md`. Suggest exporting Notion → MD and using `-d`.
- **Source contributes zero rules** — proceed but warn: "`<source>` contributed nothing useful — typo, empty page, or non-prose content."
