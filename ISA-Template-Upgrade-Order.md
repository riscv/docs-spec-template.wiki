# RISC-V org — docs-spec-template upgrade order

**Status: draft for discussion.** Phase assignments are proposals based on a
repository scan, not commitments — each one needs the owning task group to
confirm timing against its own milestones.

Scope: all 94 non-archived repositories in `github.com/riscv` as of 2026-09-17.
Ordered by when they should be migrated to `docs-spec-template` (ARC PDF +
Antora content source). Repos with no documentation build are listed last as
"no action".

Toolchain legend:
- **T4** — current template (`ARC_SUBMISSION.md`, `validate-content-source.yml`, `version-bot.yml`, `modules/ROOT/pages/`)
- **T3** — recent template fork: `src/*.adoc`, `build-pdf.yml`, pre-commit, CHANGELOG/GOVERNANCE/MAINTAINERS
- **T2** — old template fork: chapter `.adoc` files at repo root, `build-pdf.yml` only
- **ISA** — ISA-manual pipeline: `isa-build.yml`, `merge-and-release.yml`, its own `antora.yml`
- **X** — bespoke or generated build

Status legend (migration status, maintained as work proceeds):
- **Not started** — no migration work begun
- **In progress** — migration underway
- **Blocked** — waiting on a decision or prerequisite named in the Note
- **Done** — on T4 and published from the template-managed branch
- **No action** — not a documentation repo
- **Hold** - a ratifed spec repo with 

## Phase 0 — toolchain (must land before anything else)

| # | Repo | Status | Toolchain | Note |
|---|---|---|---|---|
| — | [docs-spec-template](https://github.com/riscv/docs-spec-template) | Blocked | T4 | The template. Fix the `nav.adoc` ↔ central `numbering_rules` drift (playbook says lines 7–8; `main` nav has chapters at 16–17) before seeding anyone. |
| — | [docs-resources](https://github.com/riscv/docs-resources) | Not started | — | Shared submodule: fonts, themes, `global-config.adoc`. Unblocks every phase. |
| — | [docs-dev-guide](https://github.com/riscv/docs-dev-guide) | Done | T4 | Already on the template; doubles as the authoring docs migrators read. |
| — | [fake-spec](https://github.com/riscv/fake-spec), [spec-template-test](https://github.com/riscv/spec-template-test), [template-guinea-pig](https://github.com/riscv/template-guinea-pig), [template-pippin](https://github.com/riscv/template-pippin) | Done | T4 | Sandboxes. Rehearse each phase's steps here first. |

## Phase 1 — pilots (T3, active, unratified, small)

| # | Repo | Status | Toolchain | Last push / latest tag | Why this slot |
|---|---|---|---|---|---|
| 1 | [riscv-performance-event-sampling](https://github.com/riscv/riscv-performance-event-sampling) | Done | T3, 6 `src/` adoc | 2026-04-28 · v0.6.0 | Closest to the template (Makefile differs ~120 lines). Real semver tags exercise `release-info.sh`. wavedrom ×12 + latexmath test the site extensions. Low churn, 2 open PRs. Caveat: `body.adoc` holds 3 PDF chapters, so the page split must follow PDF chapter boundaries. |
| 2 | [riscv-memory-tagging](https://github.com/riscv/riscv-memory-tagging) | Done | T3, 7 `src/` adoc | 2026-08-20 · v0.5.0 | First repo maintained by someone outside the docs team — the real test of `MIGRATION.md`. Uses `cite:` ×6 with its own `mte.bib`, so it exercises `asamBibliography`. |
| 3 | [riscv-spec-barrier](https://github.com/riscv/riscv-spec-barrier) | In progress | T3 + Vale, 6 `src/` adoc | 2026-05-25 · no tags | Tiny, already Vale-linted. Covers the "no tags yet" path that the other two can't. |

## Phase 2 — already published from a hand-rolled `-antora` branch

These already appear on antora.riscv.org via bespoke branches. Migrating them
retires those branches and puts the site version under `version-bot`.

| # | Repo | Status | Toolchain | Site branch today | Why this slot |
|---|---|---|---|---|---|
| 4 | [riscv-glossary](https://github.com/riscv/riscv-glossary) | In progress | T3 + Vale | `antora-refactor` (dev only) | Half-migrated already, 5 `src/` files, active. Finish it rather than leave a third pattern in the org. |
| 5 | [riscv-aia](https://github.com/riscv/riscv-aia) | Hold | T3, 13 `src/` adoc | `v20250312-antora` | Published, moderately active, clean `src/` layout. |
| 6 | [riscv-plic-spec](https://github.com/riscv/riscv-plic-spec) | Not started | T2, 5 root adoc | `v1.0.0-antora` | Published and ratified at 1.0; migration is mostly restructuring, no release pressure. |
| 7 | [riscv-debug-spec](https://github.com/riscv/riscv-debug-spec) | Not started | T2 + generators, 13 root adoc | `v1.0-antora` | Published, high traffic (529 stars), but has C/Python register generators in the build. Budget real time. |

## Phase 3 — active T3 forks, unratified

| # | Repo | Status | Toolchain | Last push / latest tag | Why this slot |
|---|---|---|---|---|---|
| 8 | [riscv-pqc](https://github.com/riscv/riscv-pqc) | Done | T3, 6 `src/` adoc | 2026-09-16 · v0.1 | Early in its lifecycle — migrating now means every release it ever ships is ARC-compliant. |
| 9 | [riscv-high-assurance-cryptography](https://github.com/riscv/riscv-high-assurance-cryptography) | Done | T3, 15 `src/` adoc | 2026-09-17 · v0.6 | Very active, versioned sensibly, pre-1.0. Larger content set, plus a `kat.yml` workflow to preserve. |
| 10 | [composable-custom-extensions](https://github.com/riscv/composable-custom-extensions) | Not started | T3, 17 `src/` adoc | 2026-08-19 · no tags | Active, no tags yet, so no tag-continuity risk. Largest Phase 3 content set. |
| 11 | [riscv-fast-interrupt](https://github.com/riscv/riscv-fast-interrupt) | Not started | T3, 6 `src/` adoc | 2026-09-15 · v0.20 | 300 stars and 85 commits/yr, but: default branch is `master`, uses `bytefield`, ships assembly handlers, ~100 minutes PDFs and a separate test plan. Do it only after Phases 1–2 prove the process. |
| 12 | [sig-functional-safety-whitepaper](https://github.com/riscv/sig-functional-safety-whitepaper) | Not started | T3, 23 `src/` adoc | 2026-09-07 · v1.0.0-prerelease | Whitepaper, not a spec — ARC milestones don't apply, so confirm which template mode it should use ("doc" mode). |
| 13 | [riscv-ame](https://github.com/riscv/riscv-ame) | Not started | X (`.erb` generated from riscv-unified-db) | 2026-07-01 | Content is generated, not authored. Needs a decision on how generation and the page split coexist before any migration. |
| 14 | [riscv-security-model](https://github.com/riscv/riscv-security-model) | Not started | X (`build-pdf.yml`, `specification/` dir, no Makefile) | 2026-09-17 | Very active (62 commits/yr) but doesn't follow the template layout at all. Effectively a re-seed. |
| 15 | [riscv-spmp](https://github.com/riscv/riscv-spmp) | Not started | X (`Makefile.include`, multi-spec dirs) | 2026-09-01 · v1.0.0-rc5 | Builds several specs from one repo — the template assumes one. Resolve that first. |

## Phase 4 — active T2 (root-level chapters), unratified

Each needs a file restructure into `modules/ROOT/pages/` plus the template
scaffolding, so they're slower than Phase 3 per repo.

| # | Repo | Status | Last push / latest tag | Note |
|---|---|---|---|---|
| 16 | [riscv-smmtt](https://github.com/riscv/riscv-smmtt) | Not started | 2026-09-17 · `vv0.9.0` | Most active T2 repo (100 commits/yr), 16 root adoc files. Fix the malformed `vv0.9.0` tag as part of the move — `release-info.sh` will trip on it. |
| 17 | [riscv-p-spec](https://github.com/riscv/riscv-p-spec) | Not started | 2026-09-17 · draft-2026-08-23 | Active, 180 stars, date-stamped draft tags that don't fit the ARC scheme. |
| 18 | [riscv-control-transfer-records](https://github.com/riscv/riscv-control-transfer-records) | Not started | 2026-03-10 · v1.0.0_rc2 | Mid-ratification (rc2), 8 root files. Time it between release candidates. |
| 19 | [riscv-ssrastraps](https://github.com/riscv/riscv-ssrastraps) | Not started | 2026-03-06 · no tags | No tags yet, 7 root files. Straightforward. |
| 20 | [riscv-ssdtso](https://github.com/riscv/riscv-ssdtso) | Not started | 2026-03-06 · v1.0-draft3 | Still in draft, 9 root files. |
| 21 | [riscv-dot-product](https://github.com/riscv/riscv-dot-product) | Not started | 2026-03-10 · v0.0.1 | Early tags, 9 root files. |
| 22 | [riscv-performance-events](https://github.com/riscv/riscv-performance-events) | Not started | 2026-03-07 · v0.1.0 | Early tags, 7 root files, has `event_files/` data to carry over. |
| 23 | [riscv-j-extension](https://github.com/riscv/riscv-j-extension) | Not started | 2026-03-06 · pointer-masking-v1.0.0-rc4 | 197 stars, working draft, gap-analysis material alongside the spec. |
| 24 | [riscv-smbios](https://github.com/riscv/riscv-smbios) | Not started | 2026-03-07 · v1.0 | Small (6 root files), ratified, low churn. |
| 25 | [riscv-crypto](https://github.com/riscv/riscv-crypto) | Not started | 2026-03-07 | No `docs-resources`; bespoke `vector_build-pdf.yml` plus RTL/Sail/test trees. Doc portion only. |

## Phase 5 — ratified or dormant T2/T3 (lowest value, do opportunistically)

The versioning policy is forward-looking, so these gain nothing until they cut
another release. Migrate when a TG reopens one.

| # | Repo | Status | Latest tag | Toolchain |
|---|---|---|---|---|
| 26 | [riscv-zalasr](https://github.com/riscv/riscv-zalasr) | Not started | v1.0 | T2 |
| 27 | [riscv-ssqosid](https://github.com/riscv/riscv-ssqosid) | Not started | v1.0 | T2 |
| 28 | [riscv-zabha](https://github.com/riscv/riscv-zabha) | Not started | v1.0.0 | T3 |
| 29 | [riscv-double-trap](https://github.com/riscv/riscv-double-trap) | Not started | v1.0 | T3 |
| 30 | [riscv-svvptc](https://github.com/riscv/riscv-svvptc) | Not started | v1.0 | T2 |
| 31 | [riscv-zaamo-zalrsc](https://github.com/riscv/riscv-zaamo-zalrsc) | Not started | v1.0.0 | T2 |
| 32 | [riscv-b](https://github.com/riscv/riscv-b) | Not started | v1.0.0 | T2 |
| 33 | [riscv-bfloat16](https://github.com/riscv/riscv-bfloat16) | Not started | commit-hash tag | T2 |
| 34 | [riscv-bitmanip](https://github.com/riscv/riscv-bitmanip) | Not started | — | X, last touched 2024 |
| 35 | [riscv-cfi](https://github.com/riscv/riscv-cfi) | Not started | v1.0 | T3 — **archive instead**; its own description says it's folded into the ISA manual |

## Phase 6 — ISA-manual family (policy decision, not a migration)

These already build with `isa-build.yml` + their own `antora.yml` and are
published through a different path. Decide whether they adopt the template at
all before scheduling any of them.

| # | Repo | Status | Note |
|---|---|---|---|
| 36 | [riscv-isa-manual](https://github.com/riscv/riscv-isa-manual) | Blocked | The source of the pattern; 4817 stars, on the central site under three version branches. |
| 37 | [riscv-cheri](https://github.com/riscv/riscv-cheri) | In Progress - awaiting ratification | Large, active, own `Makefile.cheri`. |
| 38 | [riscv-attached-matrix-extension](https://github.com/riscv/riscv-attached-matrix-extension) | Blocked | Active, v0.51. |
| 39 | [integrated-matrix-extension](https://github.com/riscv/integrated-matrix-extension) | Blocked | Active, v0.9.0. |
| 40 | [riscv-vme](https://github.com/riscv/riscv-vme) | Blocked | Active. |
| 41 | [zibi](https://github.com/riscv/zibi) | Blocked | Active, v0.6. |
| 42 | [riscv-zilx](https://github.com/riscv/riscv-zilx) | Blocked | Active fast-track. |
| 43 | [integer-vector-absolute-difference](https://github.com/riscv/integer-vector-absolute-difference) | Blocked | Active, v0.9. |
| 44 | [riscv-rvm-profile](https://github.com/riscv/riscv-rvm-profile) | Blocked | Active, no tags. |
| 45 | [riscv-sscpuutil](https://github.com/riscv/riscv-sscpuutil) | Blocked | Active fast-track. |
| 46 | [riscv-worlds](https://github.com/riscv/riscv-worlds) | Blocked | isa-build, no `antora.yml`. |
| 47 | [riscv-memory-protection-hypervisor](https://github.com/riscv/riscv-memory-protection-hypervisor) | Blocked | isa-build, no `antora.yml`. |
| 48 | [self-hosted-trace](https://github.com/riscv/self-hosted-trace) | Blocked | isa-build, no `antora.yml`. |
| 49 | [sdtrigpend](https://github.com/riscv/sdtrigpend) | Blocked | isa-build, no `antora.yml`. |
| 50 | [sdtrigepm](https://github.com/riscv/sdtrigepm) | Blocked | isa-build, no `antora.yml`. |
| 51 | [ft-trigger-delegation](https://github.com/riscv/ft-trigger-delegation) | Blocked | isa-build, no `antora.yml`. |
| 52 | [riscv-timing-fences](https://github.com/riscv/riscv-timing-fences) | Blocked | isa-build, no `antora.yml`. |

## Phase 7 — other document repos, separate track

| # | Repo | Status | Note |
|---|---|---|---|
| 53 | [whitepapers](https://github.com/riscv/whitepapers) | Not started | Members-only; per-paper PDF workflows. Candidate for template "doc" mode, not spec mode. |
| 54 | [riscv-library](https://github.com/riscv/riscv-library) | Not started | Front-matter pages for the RISC-V Library; already an Antora component. |
| 55 | [guides](https://github.com/riscv/guides) | Not started | RISC-V International guides — no build today. |
| 56 | [riscv-optimization](https://github.com/riscv/riscv-optimization) | Not started | Optimization guide — no build today. |
| 57 | [virtual-memory](https://github.com/riscv/virtual-memory) | Not started | Single stray adoc. |

## No action — not documentation repos

Tooling, dashboards, websites and datasets: `adm-csc-rvcap-upload`,
`adm-data-agregator`, `adm-extension-proposal`, `adm-leadership-application`,
`adm-meeting-attendance`, `adm-member-representative`, `adm-riscv-groupsio`,
`adm-riscv-sde`, `adm-riscv-software-ecosystem`, `adm-riscv-tech-hub`,
`adm-security-explorer`, `adm-spec-dashboard`, `adm-tc-dashboard`,
`developer.riscv.org`, `friendly-terminology`, `.github`, `learn`,
`meta-riscv`, `riscv-arch-test`, `riscv-docs-base-container-image`,
`riscv-isa-explorer`, `riscv-opcodes`, `riscv-tech-calendar`,
`riscv-test-env`, `riscv-tsc-priorities`, `riscv-tsc-priorities-responses`,
`riscv-unified-db`, `sail-riscv`.

Personal or stale forks — confirm then archive: `riscv-isa-manual-dmitry`,
`kersten2`.

## Cross-cutting work, per phase

1. Every migrated repo needs a `content.sources` entry **and** a
   `numbering_rules` entry in `riscv-admin/antora-dev.riscv.org`, then prod.
   The rule is line-coupled to `nav.adoc`, so derive the chapter numbers from
   the PDF and translate them to nav line numbers at merge time.
2. Repos with non-semver or malformed tags (`vv0.9.0`, `draft-2026-08-23`,
   commit-hash tags) need a tag decision before `release-info.sh` runs.
3. `riscv-non-isa/*` is out of scope here but holds most of the central site's
   current content sources (iommu, sbi-doc, trace-spec, server-platform, brs,
   uefi, rpmi, …). That pass is now scoped in
   [Non-ISA Template Upgrade Order](Non-ISA-Template-Upgrade-Order): 18 of its
   35 repos are already published from frozen `*-antora` branches, and none of
   the 35 is on T4.
