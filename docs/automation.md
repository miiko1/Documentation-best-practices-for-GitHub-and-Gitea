# Automation

Ready-to-adapt CI checks for repository documentation. The pattern: keep the
validation logic in platform-neutral scripts, and call them from thin
platform-specific workflow files (`.github/workflows/` on GitHub,
`.gitea/workflows/` on Gitea).

## What to check

| Check | Catches | Tool |
| --- | --- | --- |
| Markdown style/structure | Skipped heading levels, inconsistent fences, trailing whitespace, long lines | markdownlint-cli2 |
| Link validation | Broken relative links, dead external URLs, bad anchors | lychee |
| Spell checking | Typos in prose (with a project dictionary for jargon) | cspell / codespell |
| Generated-reference drift | Committed API/config docs that no longer match source | project-specific script |
| Example execution | Commands in docs that no longer work | script in a container |

Add a check when it prevents a real recurring problem — not because it is
popular.

## Local configuration

`.markdownlint.json` (commit it; default rules are opinionated):

```json
{
  "default": true,
  "MD013": false,
  "MD033": false,
  "line-length": false
}
```

Run locally before pushing:

```bash
npx markdownlint-cli2 "**/*.md"
npx -y lychee@latest . --no-follow --include-fragments
```

## GitHub Actions workflow

`.github/workflows/docs.yml`:

```yaml
name: docs
on:
  push:
    paths: ["**.md"]
  pull_request:
    paths: ["**.md"]
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
      - run: npx markdownlint-cli2 "**/*.md"
      - name: Link check
        run: |
          npx -y lychee@latest . \
            --no-follow \
            --exclude-mail \
            --accept 200,301,302,307,429
```

Notes:

- `paths:` filtering keeps the workflow off code-only commits.
- Lychee's default external check can be slow/rate-limited; many projects run
  it weekly on a schedule and restrict PR runs to relative links.
- Pin action versions (`@v4` or a commit SHA) — floating major tags are a
  supply-chain trade-off; SHAs are the strict option.

## Gitea Actions workflow

`.gitea/workflows/docs.yml` — same shape, Gitea Actions syntax:

```yaml
name: docs
on:
  push:
    paths: ["**.md"]
  pull_request:
    paths: ["**.md"]
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
      - run: npx markdownlint-cli2 "**/*.md"
```

Gitea Actions is Actions-compatible for this scale of workflow; anything using
GitHub-specific marketplace actions or secrets syntax needs verification on
your Gitea version. Keep the *commands* identical between the two workflow
files so local, GitHub, and Gitea runs agree.

## Shared script pattern

Put the real logic in the repo so every platform calls the same thing:

```bash
#!/usr/bin/env bash
# scripts/docs-check.sh — run from repo root; used by local dev, GitHub
# Actions, and Gitea Actions alike.
set -euo pipefail
npx markdownlint-cli2 "**/*.md"
npx -y lychee@latest . --no-follow --exclude-mail
```

```yaml
# in the workflow:
      - run: bash scripts/docs-check.sh
```

One source of truth for the checks; the workflow files stay thin wrappers.

## Keeping checks honest

- A check that always passes is worse than none — break it once on purpose to
  confirm it fails loudly.
- Waive rules in-document (`<!-- markdownlint-disable MDxxx -->`) only with a
  reason comment.
- Re-run the full check after tool upgrades; linters change defaults.
- Schedule link checks weekly; external rot is gradual, PR-blocking on it is
  painful.