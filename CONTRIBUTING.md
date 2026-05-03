# Contributing

Contributions are welcome and appreciated. This checklist improves when practitioners share what they've learned in the field.

---

## What to contribute

- **New controls** — actionable checklist items for any pipeline stage
- **Tooling additions** — open-source tools that address a specific control
- **Framework mappings** — linking existing controls to OWASP, MITRE ATLAS, NIST, or other authoritative references
- **Corrections** — broken links, outdated references, inaccurate mappings
- **New pipeline stages** — if a stage is missing entirely (e.g. federated learning, on-device inference)

## What not to contribute

- Vendor-specific or proprietary tooling without a strong open-source alternative
- Controls that are too generic to be actionable (e.g. "follow security best practices")
- Duplicate items that are already covered under a different stage

---

## How to contribute

1. **Fork** this repository and create a branch from `main`
   ```
   git checkout -b add/your-contribution-name
   ```

2. **Make your changes** to `awesome-mlsec-checklist.md` following the format below

3. **Open a Pull Request** with a clear title and description of what you added or changed and why

4. A maintainer will review and merge or request changes

---

## Checklist item format

Follow the existing pattern when adding new controls:

```markdown
- [ ] <Specific, actionable control in imperative form.>
```

When adding a new mapped vulnerability:
```
- <Framework ID + Name> → <URL>
```

When adding tooling:
```
- `tool-name` (<one-line description>): <GitHub or docs URL>
```

---

## Style guide

- Write controls in imperative form: "Do X" not "You should do X"
- Be specific — a control should be verifiable, not aspirational
- One control per bullet; don't combine two distinct actions
- Keep framework mappings to the most directly relevant entry — don't map everything to everything
- Prefer open-source tooling; note if a tool is commercial

---

## Reporting issues

If you find a broken link, outdated reference, or factual error, open an issue with the section name and a brief description. No need for a PR if it's a small correction — just flag it.
