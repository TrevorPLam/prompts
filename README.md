# Prompt Library

A shared prompt library of **rules**, **workflows**, and **analysis documents** for AI-assisted development and codebase review. Supports **Cursor IDE** and **Windsurf IDE**.

## Contents

| Location | Contents |
|----------|----------|
| [INDEX.md](INDEX.md) | Master index: all rules and workflows by category, with scopes and analysis links |
| `.cursor/rules/` | Cursor rule files (`.mdc`) — 69 rules |
| `.cursor/workflows/` | Cursor workflow procedures (`.md`) — 9 workflows |
| `.windsurf/rules/` | Windsurf rule files (`.md`) — 69 rules |
| `.windsurf/workflows/` | Windsurf workflow procedures (`.md`) — 9 workflows |
| `.prompts/` | Analysis prompts (`.md`) — 69 per-rule + 8 domain summaries (77 total) |

## Quick start

1. **Browse the index** — Open [INDEX.md](INDEX.md) for a full list of rules and workflows by category.
2. **Use rules in your IDE** — Rules in `.cursor/rules/` or `.windsurf/rules/` apply automatically based on glob patterns (see each rule’s frontmatter).
3. **Run workflows** — Use the step-by-step workflows in `.cursor/workflows/` or `.windsurf/workflows/` for debugging, PR review, launch checklists, AI security review, and performance optimization.
4. **Run analyses** — Use the prompts in `.prompts/` (e.g. with an AI or review process) to audit a codebase against the library. Per-rule files: `{rule-name}-analysis.md`. Domain summaries: `comprehensive-analysis.md`, `security-analysis.md`, `performance-analysis.md`, etc.

## Rule sync guarantee

The same 69 rule names exist in both `.cursor/rules/` (`.mdc`) and `.windsurf/rules/` (`.md`). To verify parity:

```bash
node scripts/check-rule-sync.js
```

Exits `0` if names match; exits `1` and prints missing names if not. See [scripts/README.md](scripts/README.md) for details.

## Maintenance

- **Index**: Keep [INDEX.md](INDEX.md) updated when adding or renaming rules or workflows.
- **Cursor vs Windsurf**: After changing a rule, update both `.cursor/rules/<name>.mdc` and `.windsurf/rules/<name>.md` so the two IDEs stay in sync. Run `node scripts/check-rule-sync.js` to confirm name parity.

For full usage, categories, and maintenance notes, see [INDEX.md](INDEX.md).
