# Scripts

## check-rule-sync.js

Verifies that `.cursor/rules/` and `.windsurf/rules/` contain the same set of rule names (by file basename). Cursor uses `.mdc` and Windsurf uses `.md`; the script compares the names only.

**Usage**

```bash
node scripts/check-rule-sync.js
```

- **Exit 0**: Both directories have the same 69 rule names.
- **Exit 1**: Names differ; the script prints which names exist only in `.cursor/rules/` or only in `.windsurf/rules/`.

**When to run**

- After adding a new rule (add to both `.cursor/rules/<name>.mdc` and `.windsurf/rules/<name>.md`).
- After renaming or removing a rule (update both directories, then run).
- In CI to enforce parity (e.g. `node scripts/check-rule-sync.js || exit 1`).

No npm install required; uses Node built-in `fs` and `path`.
