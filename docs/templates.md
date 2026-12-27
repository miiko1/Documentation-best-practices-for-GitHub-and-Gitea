# Templates

Copy-paste skeletons for the document types this guide covers. Replace every illustrative value; delete sections that do not apply, but preserve the reader-focused order.

## README template

```markdown
# Project name

One or two sentences: what the project does, who it is for, and its main benefit.

## Features

- Key capability and why it matters
- Another key capability

## Requirements

- Supported operating systems or runtimes
- Required versions and external services

## Installation

1. State the prerequisite setup.
2. Provide a tested installation command.
3. Describe any required configuration.

## Quick start

The shortest complete example that produces a useful result, with expected
output or a verification step.

## Usage

Two or three real examples, each demonstrating one concept, with expected
output. Link to docs/ for anything longer.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `EXAMPLE_VAR` | `value` | What it controls |

## Documentation

- [Getting started](docs/getting-started.md) — first success, tutorial style
- [Reference](docs/reference.md) — commands, options, defaults
- [Troubleshooting](docs/troubleshooting.md) — symptom-first fixes

## Support

Where to ask questions and report bugs; what information reporters should
include.

## Contributing

Pointer to CONTRIBUTING.md and the license.

## License

Name and link.
```

## Docs page template (task-oriented)

```markdown
# Page title: the task in reader terms

One sentence: what this page lets the reader do, and who it is for.

## Prerequisites

- Tools, versions, permissions, concepts assumed.

## Procedure

1. First step with the concrete command.
   Expected result: what success looks like.
2. Next step.
   Expected result: …

## Verification

How to confirm the whole task succeeded, with the exact command and expected
output.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Exact error or observed behavior | Why it happens | What to run instead |

## Related

- [Link to the canonical page for the adjacent topic](other-page.md)
```

## CONTRIBUTING template

```markdown
# Contributing to <project>

## Development setup

1. Tested clone + install sequence.
2. Environment variables (`cp .env.example .env.local` and which ones matter).

## Running tests

Exact command and expected passing output.

## Branch and pull request workflow

- Branch naming, commit style, what a review-ready PR contains.
- Documentation changes belong in the same PR as behavior changes.

## Style

Linter/formatter commands and the rules they enforce.

## License

By contributing you agree contributions are licensed under <license>.
```

## Changelog / release notes skeleton

```markdown
## vX.Y.Z (YYYY-MM-DD)

### Added

- User-visible addition, with the doc page that describes it

### Changed

- Behavior change; migration note if upgrading requires action

### Deprecated / Removed

- What, when it goes away, what to use instead

### Fixed

- Issue-linked fix
```

## Troubleshooting page rules

- Symptom-first: the reader arrives with an error message, not a topic.
- One row/section per failure mode: exact symptom → cause → fix.
- Mark anything not reproduced on your instance as *assumed*.
- Link the canonical explanation page; don't re-explain architecture inside a fix.