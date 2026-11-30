# Agent Skills

Public collection of installable AI agent skills for Claude Code and compatible agents. Each skill is a self-contained folder in `skills/` with a `SKILL.md` at its root.

## Project constraints

- Bundled scripts use JavaScript, as ES modules on Node's standard library with no dependency and no build step, and Bash for a few lines of glue; a skill's Python scripts are rewritten when that skill is rebuilt. Skills declare external CLI prerequisites in `SKILL.md` and fail with exact install and rerun guidance when an applicable tool is missing. They do not resolve tool packages at runtime. Skills that create projects or packages may install the requested dependencies.
- Skills install independently. Do not assume sibling skills are installed; follow `.agents/rules/repo-conventions.md` for cross-skill cooperation. User documentation lives in the root README, with no per-skill root README.

## Rule index

- **Authoring or evaluating a skill:** read `.agents/rules/skill-authoring.md` and use the official Anthropic `skill-creator`.
- **Frontmatter, layout, or portability:** read `.agents/rules/agentskills-spec.md`; read `.agents/rules/claude-code-skills.md` for Claude Code extensions and substitutions.
- **Flags, output paths, installation, marketplace, or CI changes:** read `.agents/rules/repo-conventions.md`.
- **Adding a test:** read [Testing](.agents/rules/repo-conventions.md#testing).
- **Shared skill instructions:** edit the owning `.agents/rules/skill-{prose,label-hygiene,execution-discipline,adversarial-verification}-rules.md` block or `.agents/rules/skill-quality-lens-rules.md`. These sources declare their recipients; the sync script updates the bundled copies.

## Validation

- Run each changed script once through its interface and report the command and its result. A skill's behavior is shown by evaluation runs, not by a script that runs; report what could not be run.
- After editing a canonical `skill-*-rules.md` block, run `python3 scripts/sync_writing_rules.py` and review the propagated diff.

## Release

Use branch `main`. Release notes belong only in the `gh release create` body; there is no `CHANGELOG.md`. Versions live only in git tags and `.claude-plugin/marketplace.json` `metadata.version`. There is no root `package.json` or `pnpm version` step.
