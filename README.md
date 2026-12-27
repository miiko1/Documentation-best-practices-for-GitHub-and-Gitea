# Documentation best practices for GitHub and Gitea

A practical guide to writing, reviewing, and maintaining repository documentation that renders and works correctly on **both GitHub and Gitea**. Use it when creating a `README.md`, a contributor guide, a tutorial, a reference page, or an entire `docs/` directory.

The guide follows its own advice: it states its audience and scope up front, keeps one canonical topic per section, uses task-focused steps with expected results, sticks to portable Markdown that both platforms render identically, and tells you how to keep it accurate over time.

## Contents

- [Quick start](#quick-start)
- [Core principles](#core-principles)
- [Choose the right documentation home](#choose-the-right-documentation-home)
- [Plan before writing](#plan-before-writing)
- [Write for readers](#write-for-readers)
- [Structure Markdown consistently](#structure-markdown-consistently)
- [Make examples trustworthy](#make-examples-trustworthy)
- [Links, images, and diagrams](#links-images-and-diagrams)
- [Design for accessibility](#design-for-accessibility)
- [Keep documentation portable across platforms](#keep-documentation-portable-across-platforms)
- [Review and test changes](#review-and-test-changes)
- [Automate routine checks](#automate-routine-checks)
- [Maintain documentation over time](#maintain-documentation-over-time)
- [Documentation definition of done](#documentation-definition-of-done)
- [Repository layout this guide recommends](#repository-layout-this-guide-recommends)
- [References](#references)

Companion pages:

- [docs/templates.md](docs/templates.md) — copy-paste README, CONTRIBUTING, and docs-page skeletons.
- [docs/checklists.md](docs/checklists.md) — author, reviewer, and existing-documents audit checklists.
- [docs/automation.md](docs/automation.md) — linting, link checking, and spell checking with GitHub Actions and Gitea Actions.

## Quick start

1. Identify the audience and the task each document helps them complete.
2. Put essential project information in the root `README.md`; put longer topics in `docs/`, one canonical page per topic.
3. Write with exactly one H1, headings in order, short paragraphs, and descriptive link text.
4. Use portable Markdown: relative repository links, language-tagged code fences, meaningful alt text, no raw HTML.
5. Run every command and test every example before publishing; show the expected output.
6. Review documentation in the same pull request as the behavior it describes.
7. Check links, anchors, and rendering on every platform the project supports.
8. Assign an owner and revise the document whenever the project changes.

## Core principles

### Start with the reader's goal

Optimize for what readers need to accomplish, not for how the project happens to be organized internally. A new user needs installation and a first successful result; a returning user needs exact reference information.

### Make the first success easy

Lead with the shortest reliable path to a useful outcome. Move uncommon configuration, troubleshooting, and design rationale to later sections or separate pages.

### Keep documentation close to the code

Store documentation in the repository so it is reviewed, versioned, and released alongside the implementation. Prefer pull requests over unreviewed direct edits.

### Prefer clarity over cleverness

Familiar words, direct instructions, conventional Markdown. Documentation succeeds when readers can find, understand, and apply it without help.

### Treat accuracy as a feature

Incorrect documentation is a defect with the same severity as broken code. Examples, commands, screenshots, defaults, and version requirements must match the current project.

## Choose the right documentation home

| Location | Best for | Avoid using it for |
| --- | --- | --- |
| Root `README.md` | Purpose, requirements, installation, quick start, support and license pointers | Full API references or long tutorials |
| `docs/` | Tutorials, how-to guides, architecture, reference, version-specific guidance | Duplicating the README |
| `CONTRIBUTING.md` | Development setup, branch workflow, tests, pull request expectations | End-user installation |
| Issue/PR templates | Reproducible bug reports, review-ready changes | Long-form documentation |
| Repository wiki | Community notes that need no release cycle | Canonical instructions that must track code |
| Releases/changelogs | Version-specific changes, migrations, deprecations | Stable tutorials and reference |

Use uppercase names for conventional entry points (`README.md`, `CONTRIBUTING.md`) and short lowercase hyphenated names for topic files (`docs/local-development.md`). Keep **one canonical page per topic**; elsewhere, summarize and link. Two copies always diverge.

## Plan before writing

Before drafting, record:

- **Audience:** who needs this, and what do they already know?
- **Outcome:** what will they be able to do after reading?
- **Scope:** what is included, and explicitly excluded?
- **Prerequisites:** tools, permissions, versions, concepts.
- **Owner:** who reviews the page when the relevant code changes?
- **Validation:** how will commands, examples, and links be checked?

Match the document type to the need (the Diátaxis split): **tutorial** (learning by doing), **how-to guide** (solve a specific problem), **reference** (precise description of commands, options, defaults, errors), **explanation** (concepts, trade-offs, decisions). Do not force all four into one long page.

## Write for readers

### Put the important information first

Begin each page with its purpose and relevance. In procedures, state the expected result before listing steps.

### Use direct, consistent language

- Active voice: "Run the tests," not "The tests should be run."
- Imperative verbs for steps: "Create," "Copy," "Verify."
- One term per concept, repository-wide; define acronyms on first use.
- Distinguish requirements from recommendations: **must**, **should**, **may**.
- Name versions explicitly instead of writing "currently" or "recently."

### Make content scannable

- One idea per paragraph; lists for discrete items, numbered lists for ordered steps.
- Conditions before instructions: "If you use a proxy, set …".
- Tables only for genuinely tabular data.
- Secondary detail goes below the main path or on a linked page.

### Avoid ambiguous instructions

**Unclear**

> Configure the application appropriately and make sure it works.

**Clear**

> Copy `.env.example` to `.env`, set `DATABASE_URL`, and run the migration command. A successful migration exits `0` and prints `Migrations complete`.

Tell readers what to expect, how to verify success, and where to look when something fails.

## Structure Markdown consistently

- Exactly one H1 per page, for its title.
- Heading levels in order; never skip H2 → H4 for visual sizing.
- Sentence-style, descriptive headings.
- Table of contents on long pages; keep its anchors synchronized.
- Blank lines around headings, lists, tables, and code fences.
- Fenced code blocks with a language identifier (`bash`, `yaml`, `json`); `text` only when there is genuinely no language.
- Backticks for filenames, commands, options, identifiers, literal values.
- Bold sparingly — not as a substitute for headings.
- No raw HTML when standard Markdown expresses the same content.

Recommended page order for task-oriented documentation: purpose and audience → prerequisites → procedure → verification and expected output → troubleshooting → related documentation.

## Make examples trustworthy

### Complete enough to run

Show required input, working directory, environment, and expected output. Avoid unexplained ellipses in executable commands.

```bash
git clone https://example.com/owner/project.git
cd project
```

That URL is illustrative. In real project documentation, use the actual repository URL and test the complete sequence.

### Separate placeholders from literal values

Use one obvious convention and state it: replace `<project-directory>` with a real path, without the angle brackets. Never put real credentials, tokens, private hostnames, or personal data in examples.

### Show success and failure

```text
Tests: 24 passed, 0 failed
```

Document common errors, causes, and recovery. Do not hide cleanup steps or destructive side effects; warn before commands that delete or overwrite.

### Keep examples maintainable

Prefer small one-concept examples. Generate reference output from the implementation when practical. Test samples in CI when they are supported behavior. Update examples when the underlying feature changes.

## Links, images, and diagrams

### Links

- Descriptive text: `[Local development setup](docs/local-development.md)`, never "click here."
- Relative links for repository content so branches, forks, and mirrors resolve.
- Match path capitalization exactly — hosting paths may be case-sensitive.
- Link to the most specific stable heading available; pin unversioned external references.
- Verify link targets and generated anchors on both platforms.

### Images and screenshots

- Prefer text when text says the same thing.
- Alt text that conveys purpose, not "screenshot."
- Crop to the relevant area; keep text legible at normal zoom.
- Store in a stable directory (`docs/images/`), reference relatively.
- Update when the UI changes; scrub secrets and personal data before capture.
- Keep large assets out of git — release attachments or object storage — and add blob patterns to `.gitignore`.

### Diagrams

Store diagram source alongside the rendered image, and provide a text explanation so meaning does not depend on visual inspection alone.

## Design for accessibility

- Logical heading hierarchy for screen-reader navigation.
- Link text that makes sense out of context.
- Alt text for informative images; empty alt only for decorative ones.
- Never rely on color, position, or an image alone to convey meaning.
- Clear table headers; no layout-only merged tables.
- Plain language; expand unfamiliar abbreviations.
- Text alternatives for diagrams and videos.

## Keep documentation portable across platforms

GitHub and Gitea both render repository Markdown, but their extensions and defaults differ.

- Prefer widely supported Markdown over platform-specific extensions.
- Verify rendering on every officially supported platform.
- Avoid raw HTML, custom styles, and theme-dependent features.
- Treat math/diagram rendering as an enhancement, never the only way to understand content.
- UTF-8 throughout; normalize line endings via repository configuration.
- Badges only when each communicates a current, useful status.
- Don't hand-maintain metadata the platform already displays.

A repository should stay understandable when its documentation is read as plain text or through a mirror.

## Review and test changes

Documentation deserves the same review discipline as code.

### Author checks

- Preview the rendered page: headings, anchors, lists, tables, images.
- Run commands from a clean or clearly described environment.
- Confirm relative links work from the document's own directory.
- Check spelling, terminology, filenames, versions, expected output.
- Remove obsolete instructions and unrelated changes.

### Reviewer checks

- **Accuracy:** does it match the implementation?
- **Completeness:** can the intended reader finish the task?
- **Clarity:** are prerequisites, steps, and outcomes unambiguous?
- **Scope:** is the change focused?
- **Maintainability:** clear owner, no new duplication?
- **Portability and accessibility:** works on supported platforms and for all readers?

Request documentation changes in the same pull request as behavior changes.

Full lists: [docs/checklists.md](docs/checklists.md).

## Automate routine checks

Automation should catch repeatable problems so reviewers can focus on meaning: Markdown linting, link validation, spell checking with a project dictionary, trailing-whitespace and line-ending detection, validation of generated reference docs, and execution of supported examples.

```bash
npx markdownlint-cli2 "**/*.md"
```

Commit the tool configuration, use the same checks locally and in CI, and keep validation scripts platform-neutral with thin platform-specific workflow wrappers. Ready-to-adapt GitHub Actions and Gitea Actions workflows: [docs/automation.md](docs/automation.md).

## Maintain documentation over time

### Assign ownership

Give each important document an accountable owner or team. Ownership means reviewing changes and accuracy, not restricting contributions.

### Update with the release process

Include documentation in feature, deprecation, migration, and release checklists. Update changelogs for user-visible changes rather than silently rewriting history.

### Use explicit version guidance

Name the versions a page covers; show each supported variant when behavior differs; never leave old commands without a deprecation or migration path.

### Revisit content regularly

Review high-traffic and high-risk pages after releases, recurring support issues, security changes, and refactors. Archive obsolete pages rather than letting them compete with current guidance.

### Learn from readers

Repeated questions, failed onboarding, and confused error reports are documentation feedback. File documentation bugs with the affected page, the reader goal, and the expected correction.

## Documentation definition of done

A documentation change is ready when:

- [ ] Audience, goal, and scope are clear.
- [ ] Prerequisites and supported versions are stated where needed.
- [ ] One H1, logical heading hierarchy.
- [ ] Instructions include verification and expected outcomes.
- [ ] Commands and examples have been tested.
- [ ] Links, images, and generated anchors are checked on all target platforms.
- [ ] Images have useful alt text; diagrams have text alternatives.
- [ ] No secrets, personal data, or confidential information.
- [ ] Related behavior and documentation changes are reviewed together.
- [ ] Obsolete or duplicated content is updated or removed.
- [ ] Automated checks pass, with exceptions justified.
- [ ] An owner is identifiable for future maintenance.

## Repository layout this guide recommends

```
repo/
├── README.md              # purpose, install, quick start, pointers (canonical, short)
├── CONTRIBUTING.md        # development workflow (for code contributors)
├── LICENSE
├── docs/
│   ├── getting-started.md # tutorial: first success, learning-oriented
│   ├── local-development.md  # how-to: run/test the project locally
│   ├── architecture.md    # explanation: concepts and decisions
│   ├── reference.md       # reference: commands, options, defaults, errors
│   ├── troubleshooting.md # how-to: symptom-first failure modes and fixes
│   └── images/            # stable home for referenced assets
├── .github/ (or .gitea/)  # thin CI workflows calling platform-neutral scripts
└── .markdownlint.json     # committed lint config
```

Not every project needs every page. Add pages when a reader need is real, not because the layout says so.

## References

Sources that informed this guide. Platform features vary by version and configuration, so verify behavior in the environments your project supports.

- [GitHub Docs: About the repository README file](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
- [GitHub Docs: Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [Gitea Docs: Markdown](https://docs.gitea.com/usage/repository/markdown/)
- [GitHub Flavored Markdown Spec](https://github.github.com/gfm/) · [CommonMark Spec](https://spec.commonmark.org/)
- [Diátaxis](https://diataxis.fr/) — the tutorial/how-to/reference/explanation split
- [Write the Docs guide](https://www.writethedocs.org/guide/) · [Google developer style guide](https://developers.google.com/style)
- [W3C WAI: Images Tutorial](https://www.w3.org/WAI/tutorials/images/) · [WCAG: Understanding Link Purpose](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html)
- [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) · [lychee](https://github.com/lycheeverse/lychee)

## Contributing

Fixes, additions, and platform-specific gotchas are welcome — open an issue or pull request in this repository. Keep changes portable (both platforms), tested (rendered and linked), and in the style this guide practices.