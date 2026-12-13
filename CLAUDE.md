# CLAUDE.md

Context for Claude Code sessions in this repo.

## What Is This

The people behind hackersandwizards.dev/team, one directory each under
`src/content/practitioners/<slug>/`: `bio.md` (frontmatter plus the English text), `bio.de.md`
(the German text) and `photo.webp`. Optionally `bio.short.md`, a version of the English bio
capped at 300 characters for conference CfPs and speaker forms; no collection loads it, so it is
storage only and the website never renders it. The website renders its profiles from this package:
each folder's generated `entry.json` and `photo.webp` under the `./practitioners/*` export
(`bun run export` writes the `entry.json` files, `src/lib/export.test.ts` fails while one is stale;
`EntryJson` in the `./schema` export is their type, `portraitMinimum` there the smallest side a
portrait may have). Who is shown there and
in which group is the website's roster and lives only there; every line about a person, title and
expertise included, lives here. This repository is public: anything else about a named person,
such as whether they answered, a mail draft to them or a score of their portrait, goes into an
item or report in Company OS (`docs/agent-work/`), never into a file or commit message here.

`bun run portrait <in> <out.webp>` turns a source photo into
`photo.webp`: square crop, capped at 1024 px by default, never upscaled, WebP q82. The
`practitioner-bio` skill names when to use a larger `--size`. `--retouch` (white balance,
highlight roll-off) and `--sharpen` (sharp-2) are candidates, never defaults: a blind review against
the current file decides, as in `docs/agent-work/2026-11-08-portraits.md`.

Each practitioner improves their own entry here by pull request (`CONTRIBUTING.md`), and that
change is their yes to the entry. The one workflow for h&w is the `practitioner-bio` skill in
`.claude/skills/`: it reviews and merges such a pull request, drafts the mail that asks for one, or
interviews the person. A practitioner edits their own entry and nobody else's; an h&w colleague
edits one only from that person's own words and commits it after their yes to exactly that
content. No public host serves a build while an `active`
entry carries neither its person's own change nor their yes to its text
(`docs/agent-work/items/work-practitioner-roster.md`, Before any public host).

## Layers

Pages can import layouts, components and library modules. Components can import other components
and library modules. `.oxlintrc.json` blocks imports from `src/lib` into `src/components`,
`src/layouts` and `src/pages`, and from `src/components` into `src/layouts` and `src/pages`.
Both checks apply to tests, type imports, dynamic imports and Astro scripts. Library tests may
import the export script.

## Catalog

`bun run catalog` (or `bun run dev`) serves it at practitioners.localhost/catalog/: scaffolding's
catalog preset in `astro.config.ts`, one story per component in `catalog/stories/` on real entries
(`catalog/coverage.test.ts` holds that), the brand elements the pages use on its home. It shows
drafts, so it builds only where drafts render: the dev server and the gate's preview build.

## Gate

`bun run test` runs Vitest under Bun. Add a test file path to run that file on its own.

`bun run mutation` runs the Vitest suite against Stryker mutants in `src/lib` and the export,
pull-request and portrait scripts. It runs outside the gate with a 15-minute cap and writes
`.stryker-reports/mutation.json`.

`src/lib/schema.ts` is the contract; `.githooks/pre-commit` runs `astro check` against it when a
bio is staged, and `.githooks/README.md` lists what else it runs for which path. `bun install`
enables the hooks per clone. A pull request skips them, so `.github/workflows/pull-request.yml`
runs betterleaks, `bun run pull-request` (only the bios, `entry.json` and images of one folder) and
`astro check` over its commits; that is the only CI. It skips `bun run check`
and `check-confidential`, which a reviewer runs locally (`practitioner-bio`).

## Dependencies

TypeScript uses scaffolding's two packages. `typescript` gives `astro check` and
typescript-eslint the TypeScript 6 compiler API from `@typescript/typescript6`.
`@typescript/native` provides the TypeScript 7 `tsc` executable.
