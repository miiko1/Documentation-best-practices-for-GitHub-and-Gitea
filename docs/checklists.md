# Checklists

Operational checklists behind the guide's review and maintenance sections. Copy them into pull request templates, review scripts, or per-document audits.

## Author checklist (before opening a PR)

- [ ] The page opens with purpose and audience; a reader knows within 10 seconds whether it is for them.
- [ ] Exactly one H1; heading levels in order, no skips.
- [ ] Steps are imperative, one idea per step, conditions stated before instructions.
- [ ] Every command was run in a clean or clearly described environment.
- [ ] Expected output shown for commands where it aids verification.
- [ ] Placeholders use one consistent convention and are explained.
- [ ] Relative links resolve from this document's own directory.
- [ ] Code fences carry language identifiers.
- [ ] Images have purpose-conveying alt text; no secrets or personal data in captures.
- [ ] Terms match the rest of the repository (one term per concept).
- [ ] Versions are named explicitly; no "currently" or "recently".
- [ ] Obsolete instructions removed, not appended-to.
- [ ] The change is scoped: no unrelated edits riding along.

## Reviewer checklist

- [ ] **Accuracy** — every claim matches the current implementation; spot-run at least one command.
- [ ] **Completeness** — the intended reader can finish the task with only this page plus linked prerequisites.
- [ ] **Clarity** — no ambiguous instructions; success and failure are distinguishable.
- [ ] **Scope** — focused change; docs updated in the same PR as the behavior they describe.
- [ ] **Maintainability** — owner identifiable; no new duplication of another canonical page.
- [ ] **Portability** — renders correctly on every supported platform (GitHub, Gitea); plain-text readable.
- [ ] **Accessibility** — heading hierarchy, link text, alt text, no meaning carried by color/position alone.
- [ ] **Security** — no tokens, private hostnames, personal data, or credentials in examples.

## Definition of done (merge gate)

- [ ] Audience, goal, scope clear.
- [ ] Prerequisites and supported versions stated.
- [ ] Examples tested; expected output shown.
- [ ] Links, images, anchors verified on all target platforms.
- [ ] Automated checks (lint, link check, spell) pass; exceptions justified in the PR.
- [ ] Related pages updated or the duplication removed.
- [ ] Owner assigned.

## Existing-documents audit checklist

For reviewing a whole `docs/` tree or a repository's documentation estate:

1. **Inventory.** List every page; note last-modified date and owner (blank owner = finding).
2. **Orphans.** Pages nothing links to; either link them from an index or archive them.
3. **Duplication.** Topics with two canonical homes; keep one, convert the other to a pointer.
4. **Drift.** Spot-run commands and examples from the oldest pages first — they drift most.
5. **Version claims.** Anything saying "current", "latest", or naming a version: verify or date it.
6. **Broken links.** Run a link checker (see [automation.md](automation.md)); fix or remove.
7. **Placeholder leakage.** `<...>`, `example.com`, TODO markers, commented-out blocks.
8. **Secrets.** Grep for token patterns, private IPs per the project's scrub rules, passwords.
9. **Structure.** One H1 per page, ordered headings, TOC on long pages.
10. **Platform rendering.** View one representative page raw on each platform; fix anything that depends on renderer extensions.

Record findings as issues tagged per page so the audit becomes work items, not a report nobody reads.

## Documentation bug report template

```markdown
**Page:** docs/path-or-README-section
**Reader goal:** what the reader was trying to do
**What the doc says:** the incorrect or missing instruction
**What is true:** the verified current behavior (with evidence: command output, version)
**Suggested fix:** the replacement text or steps
```