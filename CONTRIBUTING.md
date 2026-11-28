# Contributing

Two rules cover most of it:

1. **A figure without a source does not go in.** One number, one date, one link.
2. **Open an issue before a large merge request.** Settling the data question
   first usually halves the code.

French or English, whichever is easier for you. A free **Framagit** account is
the only requirement for reporting.

**Which repository?** The figures live in
[manifestigations/Dataset](https://framagit.org/manifestigations/Dataset); the
charts, pages and copy live here. A number is corrected **there**, never here —
this repository only re-exports the Dataset files (see §2).

**Where to work.** `framagit.org` is canonical: issues, merge requests, CI and
the published site. The GitHub project of the same name is an automatic push
mirror, used only because GitHub hosts the `@manifestigations/dataset` package
registry and runs a consume smoke test against it. A pull request opened on
GitHub is overwritten by the next mirror push, so open a merge request here.

---

## 1. Reporting a figure (no code, no install)

Use the [figure form](https://framagit.org/manifestigations/Dataset/issues/new?issuable_template=report-a-figure)
or a plain issue in the **Dataset** repository. Include:

| Field                    | What we need                                                                                                         |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| What the number measures | crowd, strikers, arrests, injuries (which side), blockaded schools, damage, cost of policing                         |
| Where and when           | the date (`YYYY-MM-DD`), and the territory — national, a region, a city, one institution                             |
| The number as published  | keep the range if the publisher gives one; do not average two publishers for us                                      |
| The source               | a URL, a report title and page, or outlet and date. Paywalled or PDF is not an obstacle: say so and we will fetch it |
| Who published it         | and whether it is a **count** or an **estimate** — charts distinguish the two                                        |

The form is a Markdown template, not a web form: Framagit has no equivalent of
GitHub's YAML issue forms, so the fields above are headings you fill in.

If you are reporting something from the illegal-act register — an alleged act, a
charge, a hearing — add which side it is attributed to, and, for a far-right
group, the word the source used and who used it. A register record without that
attribution cannot be entered.

If you are reporting an injury, add which side the person was on and — when a
source states it — what the injury is, not just how serious it was. "Blessé
grave" records a severity; "éborgné", "amputation", "traumatisme
crânio-facial" record a type. Only the second can be classified, and the site
never guesses the first.

Also welcome as issues **here**, in this repository:

- a chart that is wrong: a range drawn from a single publisher, an interpolated
  gap that should have stayed empty, a detached point joined to the line;
- a classification that overreaches: an ICD-10 code shown as if it were a
  patient's diagnosis, or a severity label given an injury type it never stated;
- an accessibility problem: tab order, canvas descriptions, contrast,
  black-and-white maps under `prefers-contrast`;
- French copy that reads like a translation — because it is one.

If you count in the street (street medic, legal observer, anyone keeping a
tally), the field guide is still being written; propose a topic in an issue.
What to note in the moment: time, place, who was counting, and the limit of what
was counted. A count and an estimate are different data — note which one you
have, and never round a count up into an estimate. Always the denominator.
Consent, anonymity and safety override the data point, every time.

### Sharing a chart

Link the page, not a screenshot: the figures stay current and the source travels
with them. Cite the range, not one of its bounds — "between 175,000 and 197,000"
is the result; a single bound is half a truth. Say what the chart does not show:
each page states its gaps under its title. Point to the page's Sources section
so the number can be checked without trusting us.

---

## 2. Data is not edited here

Every file under `src/data/` in this repository except `src/data/notes.ts` is a
one-line re-export shim into `vendor/dataset/src/data/…`. The figures are
authored in [manifestigations/Dataset](https://framagit.org/manifestigations/Dataset)
and reach the site as source imports.

Concretely:

- To change a figure, follow the
  [Dataset CONTRIBUTING](https://framagit.org/manifestigations/Dataset/blob/main/CONTRIBUTING.md)
  and open the merge request there.
- **Do not edit a shim.** An edit there is overwritten the next time
  `scripts/make-shims.js` runs, and it is invisible to review in the repository
  that owns the data.
- **Do not run `node scripts/make-shims.js` without reading it first.** It
  rewrites every `.ts` under `src/data` with no exclusion list, so it will
  replace `src/data/notes.ts` — which is hand-written note copy — unless a
  matching file exists in `vendor/dataset/src/data/`.
- If imports under `src/data/…` fail to resolve, the `vendor/dataset` checkout
  is missing; that is a setup problem, not a data problem.

The one piece of data-adjacent copy authored **here** is `src/data/notes.ts`:
the wording of a note attached to a cell by `noteRef`. It must exist in both
languages, and it is the only file under `src/data/` you may edit.

```bash
# after a data change has merged in Dataset, move the pin
git submodule update --remote vendor/dataset
git add vendor/dataset
```

A data merge that is not pinned here is not live, and a pinned submodule commit
that is older than a new `ChargeId` makes `src/copy/legal.ts` fail to compile.
That error is a pin problem, not a copy problem — check `git submodule status`
before editing labels.

The same applies to the injury codebook: `CODE_SPANS` and every `NativeLabel`
id it keys on arrive from `Dataset`. If `src/sections/casualties/tables.ts`
reports a label id it cannot resolve, the pin is older than the codebook.

### The pin and the package are two halves of the same sync

`vendor/dataset` gives the shims their **source**. `@manifestigations/dataset`
in `package.json` gives `src/copy/types.ts` its **built types** — the `ChargeId`
union, `ActRecord`, `Sitting`. They can disagree:

| Symptom                                                                | Cause                                                                                          |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `src/data/…` fails to resolve                                          | `vendor/dataset` is not checked out                                                            |
| a type error names a `ChargeId` you cannot find                        | the dependency version is older than the vocabulary, or the pin is older than the type package |
| the build emits types from a different commit than the source you read | the pin and the dependency version were bumped separately                                      |

So a data sync is two lines, both in the same commit:

```bash
git submodule update --remote vendor/dataset
pnpm add @manifestigations/dataset@latest   # then commit package.json + pnpm-lock.yaml
```

The `.gitmodules` URL is relative (`../Dataset.git`), so it resolves against
your own clone's remote — fork, mirror or canonical — with no edit.

---

## 3. Editing code

The stack, in full: TypeScript, no framework, one esbuild bundle, Chart.js on
canvas, plain DOM helpers, CSS in one file. All pages share one bundle; each
page's HTML shell carries `data-page`, and `src/entry/main.ts` mounts only that
page's sections (every mount is guarded).

### 3.1 Set up

```bash
git clone --recurse-submodules https://framagit.org/manifestigations/Protest-Data-Observatory.git
cd Protest-Data-Observatory

# one dependency lives on GitHub Packages, which needs a token even when public.
# Classic PAT, scope read:packages. Put it in ~/.npmrc, never in the repo.
# `npm config set` is the command that writes that file; pnpm reads it too.
npm config set //npm.pkg.github.com/:_authToken <classic PAT>

pnpm install # Node ≥ 22.18, pnpm 12.23.0
pnpm run dev # watch build + dev server on http://127.0.0.1:3000
pnpm run typecheck
```

If you cloned without `--recurse-submodules`, run
`git submodule update --init --recursive` — and if you already cloned before the
migration, `git submodule sync --recursive` first, then the update. Without
`vendor/dataset`, nothing under `src/data/` resolves and the build fails on the
first import.

`pnpm run dev` runs `scripts/build.ts --watch` and spawns `server.ts`. There is
no `dev:server` script; run `node server.ts` if you want the server alone.

**Why pnpm, and which version.** The lockfile is `pnpm-lock.yaml`. pnpm is
pinned to 12.23.0 in `package.json` (`packageManager`) and in `.mise.toml`:
`mise install` gets the right one, or `npm install -g pnpm@12.23.0`. Do not use
Corepack. pnpm refuses to install when the lockfile was written by a newer major
than the running pnpm, so a mismatched local version fails loudly rather than
silently rewriting the lockfile.

pnpm runs **no** dependency build script that `pnpm-workspace.yaml` does not
list under `allowBuilds`, and `strictDepBuilds` is on: `esbuild` is the only
entry today. If an install appends a package there with a placeholder value,
read what its postinstall actually does before setting it to `true` — that is a
supply-chain decision, not a config chore.

**Why the token is needed.** `@manifestigations/dataset` is published to GitHub
Packages, and GitHub requires an access token to install from it even though the
package is public. Fine-grained tokens are not accepted by the npm registry;
it must be a classic token with `read:packages`. The repository's `.npmrc`
deliberately contains only the scope mapping, so that its absence breaks the one
private-scope dependency rather than every install. pnpm reads registry and auth
settings from `.npmrc` only, and it does not expand `${…}` in a project-level
`.npmrc` — that is why the token belongs in `~/.npmrc` and never in a tracked
file.

### 3.2 Good places to start

- `src/charts/` — specs, datasets, axes, tooltips, plugins. A range drawn from
  a single publisher, or a gap that got interpolated, is a chart bug worth
  fixing.
- `src/charts/trellis/` — the multi-panel engine behind the historical pages.
- `src/sections/casualties/` — the casualty tables, including the ICD-10 / AIS
  codebook, and their copy in both locales.
- `src/core/colors.ts`, `src/charts/palette.ts` — colour and the hollow-point
  rule for detached cells.
- `src/core/a11y.ts`, `src/site/routes.ts` — tab order, breadcrumbs, page table.
- `src/copy/{en,fr}/` — wording, `Bi = { en, fr }` next to the module using it.
- `src/copy/legal.ts` — labels for the illegal-act register, keyed by Dataset
  ids.
- `src/sections/` — one folder per page area.

### 3.3 Conventions

- Never hardcode a user-visible string: add it as `{ en, fr }` and read it
  through `t()` / `bi()`. A string that exists in only one language is a bug.
- French is authored, not machine-translated.
- A chart module imports figures through `src/data/…` (the shims), never a
  literal number.
- No new dependencies without an issue first. There is no test framework;
  `pnpm run typecheck`, `pnpm run lint`, `pnpm run format:check` and the build
  are the check. A dependency that needs a postinstall also needs a reviewed
  entry in `allowBuilds` (see §3.1).
- Keep the bundle working without JavaScript for content that is in the HTML
  shells, and keep canvas descriptions in sync when a chart changes.
- Markup goes through `html` from `src/core/html.ts`. One root element per
  template, siblings via `mount`, and every interpolation is a text node — a
  code, a count or a label inserted with `${…}` can never inject markup.

**Labels are total maps, and that is the point.**

- `CHARGE_LABELS` in `src/copy/legal.ts` is `Record<ChargeId, Bi>`. It is not a
  `Partial`, and a missing key is a type error, not an inconvenience to be
  silenced. If the error names ids you have never heard of, the submodule pin is
  ahead of what you have — see §2.
- A `ChargeId` is added in `Dataset` (`vocabulary.ts` and `charges.ts`) and is
  labelled here. One repository without the other does not build.
- A label names an offence. It never states where the case stands, and it never
  carries a count: `attroupement` is "Participation in an unlawful assembly
  after a warning to disperse", not "convicted of unlawful assembly".

**Act and sitting notes** live in `src/copy/{en,fr}/chart.ts` under `actNotes`,
keyed by the record id from `Dataset`. `noteText()` resolves `{ k: "act", id }`
there and falls back to `actNoteMissing`, so a missing key renders a sentence
rather than an empty string.

A note explains **provenance and procedure**: who published it, when, that a
date is derived and from what, what the source does not say, which step a case
has reached. It must not restate the `status` or the `count`. Those are fields:
the row prints them from the record, and a note that repeats them is a second
home that will contradict the first the day the record moves.

**Three kinds of note, three homes.** Metric-cell notes are structured copy in
`src/data/notes.ts` (the only file under `src/data/` edited here). Chart-series
notes (`obsNotes`, `cumulativeAdded`, `cumulativeCarried`, `deployNotes`) and
the act/sitting notes are string maps in `src/copy/{en,fr}/chart.ts`. Cost notes
are in `src/copy/{en,fr}/costs.ts`, keyed by `CostNoteRef`. Adding a `NoteRef`
kind means adding a branch in `src/charts/notes.ts`; the switch ends in
`default: return ""`, so a missing branch fails silently.

**The injury codebook has its own two-locale surface.** `CasualtyCopy` is the
type of the section's copy object, and its `aisRegion` and `grain` members are
`Record<AisRegion, string>` and `Record<Grain, string>`. Both are total: a new
body region or a new grain in `Dataset` will not compile here until every
locale names it. That is deliberate — an unlabelled region would otherwise
render as a bare `upperExtremity` on a French page.

### 3.4 Build and commit

```bash
pnpm run build
pnpm run typecheck
git add src docs/bundle.js docs/styles.css
git commit -m "charts: keep hollow points after the pagination move"
```

`docs/bundle.js` and `docs/styles.css` are **committed artifacts** — Framagit
Pages serves them as-is and there is no CI build. A MR that changes `src/`
without rebuilding leaves the live site stale. The `bundle-in-sync` job rebuilds
in CI (`pnpm run build`) and warns, on merge requests only, and `allow_failure`
is on: the warning is a reminder, not a gate. Do not read its green tick as a
substitute for rebuilding before you push.

**Do not commit `docs/*.map`.** Sourcemaps are emitted only by a `--watch`
build (`sourcemap: dev`), so a one-shot `pnpm run build` cannot produce them —
a committed map would silently describe a different bundle from the one being
served.

A new casualty coding table needs no HTML shell change: `codingTable()` mounts
into the existing casualties section, which `docs/2026/violence.html` already
hosts. It does need both locales of the copy and a rebuilt `docs/bundle.js` and
`docs/styles.css` — the table is generated, not static markup.

Comments:

- File header. Every module opens with a `/** */` block: what it is, what it may import, what it must not touch. One file, one job.
- `/** */` for anything exported or non-obvious; `//` for a single line inside a function; `/* */` when a comment runs to more than one line. Never `// +`, never numbered `/* 3. …` lists.
- Banners are `/* ── Title ───────── */` inside a file, `/* ====== path — purpose ====== */` only for the file header. No `-----`.
- No change-log comments. "was 0.18", "now dims through `fade()`" belongs in the commit message. Keep the reason, drop the history.
- A comment states a fact about the code next to it, including limits: a number in prose must match the literal below it, and every arithmetic comment (1,233 − 1,167 = 66) is checkable by hand.
- Prose is a claim, not a wish. If the code does not do it, the comment is a bug report — file it, don't word it away.
- Wrap at 80 columns, no trailing whitespace, `colors.ts` not `colours.ts`.

---

## 4. Merge request checklist

- [ ] No file under `src/data/` edited except `notes.ts`; any figure change
      links to the Dataset merge request.
- [ ] Ranges are kept as ranges; nothing averaged across publishers.
- [ ] Flags describe the data, not the drawing.
- [ ] Gaps left empty; derived cells flagged `e` with the arithmetic in the note.
- [ ] Any new string exists in both `en` and `fr` (`notes.ts` included).
- [ ] Any new `actNotes` key exists in both `src/copy/en/chart.ts` and
      `src/copy/fr/chart.ts` — a miss renders `actNoteMissing`, silently.
- [ ] Any new `ChargeId` has a `CHARGE_LABELS` entry; the map is total, so this
      is a compile error if missed.
- [ ] Any new `AisRegion` or `Grain` member is labelled in both
      `src/sections/casualties/copy.en.ts` and `copy.fr.ts`.
- [ ] A new coding span has its `NativeLabel` id and its `CODE_SPANS` entry in
      `Dataset`, and the submodule pin is bumped.
- [ ] If the pin moved, the `@manifestigations/dataset` version in
      `package.json` matches it, and `pnpm-lock.yaml` is committed with it.
- [ ] `package.json` and `pnpm-lock.yaml` are always committed together; no
      `package-lock.json` in the diff.
- [ ] No ICD-10 code is presented as a diagnosis, and no ISS/NISS/TRISS is
      computed from a span.
- [ ] `pnpm run typecheck`, `pnpm run lint`, `pnpm run format:check` and
      `pnpm run check:comments` pass.
- [ ] `pnpm run build` was run; `docs/bundle.js` and `docs/styles.css` committed.
- [ ] No `.map` file staged.
- [ ] `content/data-problems.md` updated if you settled a known data problem
      (the prose lives here; the resulting cell change lands in Dataset).

The same list is in `.gitlab/merge_request_templates/default.md`, so it appears
in the merge-request body without anyone copying it. CI runs the mechanical
half; the boxes above are the judgement calls it cannot make.

We will not merge: a figure with no source, a silently interpolated gap, a
translated source label, a flag removed to smooth a line, a hand-edited shim, a
label that asserts a verdict, or a source change without the rebuilt bundle.

## Commit messages

Descriptive, often lowercase, sometimes numbered when part of a series:

```
charts: keep hollow points after the pagination move
project structure refactor, pt 2.3 (splitting episodes.ts)
copy: name the curfew in both locales
legal: label the three new charges in both locales
casualties: render the ICD-10 / AIS codebook in both locales
```

State data changes explicitly in the **Dataset** repository (`data:`, which
figure, which date, which publisher). If an LLM drafted the change, say so in a
`Co-authored-by:` trailer — this project is explicit about what is
machine-written.
