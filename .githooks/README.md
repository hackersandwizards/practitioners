# Git hooks

Project-scoped hooks, enabled per clone by `bun install` (`git config core.hooksPath .githooks`).
The gate runs on the machine that makes the edit. A pull request skips it, so
`.github/workflows/pull-request.yml` runs only betterleaks, `bun run pull-request` and `astro check`
over its commits.

The structure step of `bun run check` verifies the scaffolding skeleton and flags rules enabled
in both Oxlint and ESLint on the same code. The structure allowances in `package.json` cover
exactly `.githooks/pre-push`, `.githooks/pre-commit` and `.githooks/commit-msg` so practitioners can
commit and push a bio from a fork without betterleaks or the confidential-terms list.

| Staged                                                        | Gate                                                                        |
| ------------------------------------------------------------- | --------------------------------------------------------------------------- |
| anything but `src/content/`, `.claude/`, README.md, CLAUDE.md | `bun run check`: scaffolding's gate, its confidential audit of the index, brand's colour scan, the preview build and its internal link crawl (`check:links`) |
| otherwise, a bio or portrait                                  | `astro check`, each `entry.json` fresh, and `check-confidential --staged --list-optional`: with h&w's confidential list, a refusal for a file it cannot read (images by macOS OCR) and for a stale or broken list; without one, a warning, for such a file too (scaffolding's docs/confidential.md, `--list-optional`) |
| otherwise, `.claude/`, README.md or CLAUDE.md                 | `check-confidential --staged` in place of the optional scan: it needs the list |

First, each practitioner folder the commit touches must match the index, `entry.json` included, so
the checks read what the commit holds; a content commit also waits while any code outside
`src/content/` differs from it. The content row runs only the export test, so a practitioner's own
commit is never held to a count or list kept outside their folder; h&w runs `bun run test` before a
content commit (`practitioner-bio`).

`pre-push` runs scaffolding's purged-history check. It refuses a push that carries a commit listed in
`.confidential-purged.json`, the commits the history rewrites of 10.11. and 11.11. replaced, and reads no
confidential list. The pinned skeleton runs the changed-path gate on branch pushes. Practitioners
can push their bios to forks without that gate's confidential list. After any further history rewrite,
add the replaced commits, every commit that descends from the old root on origin's branches, tags
and `refs/pull/*` and in the maintainer's clone (reflogs and unreachable objects included), with `bun run --silent check-confidential purged <sha>... > .confidential-purged.json`,
then `bun run format`: the command keeps the staged list's salt and entries.
