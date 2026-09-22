# RISC-V non-ISA org — docs-spec-template upgrade order

**Status: draft for discussion.** Phase assignments are proposals based on a
repository scan, not commitments — each one needs the owning task group to
confirm timing against its own milestones.

Scope: all 35 non-archived repositories in `github.com/riscv-non-isa` as of
2026-09-17. Companion to [Template Upgrade Order](Template-Upgrade-Order),
which covers `github.com/riscv`.

Toolchain legend (same as the ISA page):
- **T4** — current template (`ARC_SUBMISSION.md`, `scripts/release-info.sh`, `validate-content-source.yml`, `version-bot.yml`, `modules/ROOT/pages/`)
- **T3** — recent template fork: `src/*.adoc`, `build-pdf.yml`, pre-commit, `dependencies/`
- **T2** — old template fork: chapter `.adoc` files at repo root, `build-pdf.yml` only
- **X** — bespoke or generated build

Status legend (migration status, maintained as work proceeds):
- **Not started** — no migration work begun
- **In progress** — migration underway
- **Blocked** — waiting on a decision or prerequisite named in the Note
- **Done** — on T4 and published from the template-managed branch
- **No action** — not a documentation repo

## Two facts that shape every phase

**1. No repository in this org is on T4.** Not one of the 35 carries
`scripts/release-info.sh`, `validate-content-source.yml` or `version-bot.yml`.
The highest toolchain present is T3. Every repo below needs the full
`MIGRATION.md` path, not a version bump.

**2. Half the org is already on the site via bespoke branches.** 18 non-ISA
repos are live `content.sources` entries in
`riscv-admin/antora.riscv.org` (`antora/antora-playbook.yml`), every one of them
pointing at a hand-rolled `*-antora` branch rather than at `main`. Those
branches are frozen snapshots: the spec's `main` has no Antora layer, so the
site silently drifts from the source of truth after every merge. Retiring them
is the point of this migration, which is why they are ordered first here —
the reverse of the ISA page, where most repos were not yet published.

### The superseded symlink layout

An "Antora refactor" was merged into `main` across four repos on 2026-03-19 and
then reverted, because the project moved to a different layout. Both layouts
keep exactly one copy of each chapter; they disagree on which tree owns it.

| | Superseded (March 2026) | Current template |
|---|---|---|
| Canonical content | `src/*.adoc` | `modules/ROOT/pages/*.adoc` |
| Other tree | `modules/ROOT/pages/*` are **symlinks** into `src/` (git mode `120000`) | `src/<spec>.adoc` is a PDF-only assembler |
| Mechanism | filesystem symlink | `include::../modules/ROOT/pages/x.adoc[leveloffset=+1]` |

Reverted: riscv-semihosting (#76), riscv-acpi-ffh (#23), riscv-rpmi (#155),
riscv-sbi-doc (#259). The `revert-*-antora-refactor` branches are still present,
and `main` carries no `antora.yml` in any of the four.

**riscv-acpi-rimt is the one repo still on the superseded layout** — on `main`
*and* on the `v1.0-antora` branch the live site consumes. Its ten
`modules/ROOT/pages/` entries are symlinks into `src/`, except `copyright.adoc`
and `index.adoc`. It therefore needs the same revert the other four got, plus
the new layout on top; it is a cleanup, not a head start. Unmerged
`antora-refactor` branches also linger on riscv-server-soc and riscv-iommu.

## Phase 0 — prerequisite

| Repo | Status | Toolchain | Note |
|---|---|---|---|
| [riscv/docs-spec-template](https://github.com/riscv/docs-spec-template) | Blocked | T4 | Same blocker as the ISA page: the `nav.adoc` ↔ central `numbering_rules` line coupling must be settled before seeding anyone. |

## Phase 1 — pilot

| # | Repo | Status | Toolchain | Latest tag / site branch | Why this slot |
|---|---|---|---|---|---|
| 1 | [riscv-rqsc](https://github.com/riscv-non-isa/riscv-rqsc) | Not started | T3 + pre-commit | v1.0.0 · `v1.0.0-antora` | The cleanest live content source in the org: `src/` split already done, real semver tags, one site branch to retire, 9 adoc files, 2 open issues, and no refactor/revert history to unwind. Produces the worked example — and proves a `*-antora` branch can actually be retired — before the pattern is copied 17 times. |

## Phase 2 — live content sources, T3, single site branch

`src/` split already done; one `*-antora` branch to retire each. These are the
cheapest real migrations in the org.

| # | Repo | Status | Toolchain | Latest tag / site branch | Note |
|---|---|---|---|---|---|
| 2 | [riscv-server-soc](https://github.com/riscv-non-isa/riscv-server-soc) | Not started | T3 + pre-commit | v1.0 · `v1.0-antora` | Has an unmerged `antora-refactor` branch (superseded layout) to close or delete first. |
| 3 | [riscv-rpmi](https://github.com/riscv-non-isa/riscv-rpmi) | Not started | T3 | v1.0 · `v1.0-antora` | 29 adoc files. Carries the March revert (#155), so the symlink layout has to stay out. |
| 4 | [riscv-semihosting](https://github.com/riscv-non-isa/riscv-semihosting) | Not started | T3 | `1.0` · `v1.0-antora` | Carries the March revert (#76). Tag `1.0` lacks the `v` prefix — fix before `release-info.sh` runs. |
| 5 | [riscv-acpi-rimt](https://github.com/riscv-non-isa/riscv-acpi-rimt) | Not started | T3 + superseded symlink layout on `main` | v1.0.0-rc5 · `v1.0-antora` | The only repo still carrying the abandoned layout in `main`. Strip the symlinks, promote `modules/ROOT/pages/` to canonical, rebuild `src/rimt-spec.adoc` as a `leveloffset` assembler. Unratified, so a mistake costs little — but it is the same work as the other four plus a teardown, not less. |

## Phase 3 — live content sources, T2, single site branch

Same as Phase 2 plus the `src/` reorganisation, which has to land before the
`modules/` mirror.

| # | Repo | Status | Toolchain | Latest tag / site branch | Note |
|---|---|---|---|---|---|
| 6 | [riscv-ras-eri](https://github.com/riscv-non-isa/riscv-ras-eri) | Not started | T2 | v1.0 · `v1.0-antora` | 7 adoc, 2 open issues. Smallest of the group — do it first. |
| 7 | [riscv-uefi](https://github.com/riscv-non-isa/riscv-uefi) | Not started | T2 | `1.0.0` · `v1.0-antora` | 6 adoc, 1 open issue. Tag lacks `v` prefix. |
| 8 | [riscv-e-trace-encap](https://github.com/riscv-non-isa/riscv-e-trace-encap) | Not started | T2 | `vv0.0.7` · `v1.0-antora` | Malformed `vv` tag; site branch says v1.0 while the tag says v0.0.7 — resolve the mismatch. |
| 9 | [riscv-cbqri](https://github.com/riscv-non-isa/riscv-cbqri) | Not started | T2 | `varch-review` · `v1.0-antora` | Non-semver tag needs a decision before `release-info.sh`. |
| 10 | [riscv-brs](https://github.com/riscv-non-isa/riscv-brs) | Not started | T2 | v1.0 · `v1.0-antora` | 22 adoc, 18 open issues — more in-flight churn to rebase over. |
| 11 | [riscv-server-platform](https://github.com/riscv-non-isa/riscv-server-platform) | Not started | T2, legacy `build.yml` | v1.0 · `v1.0-antora` | Still on the pre-`build-pdf.yml` workflow name; needs the workflow rename too. |
| 12 | [riscv-trace-spec](https://github.com/riscv-non-isa/riscv-trace-spec) | Not started | T2 | `version1` · `v2.0-20250616-antora` | 34 MB tree, 31 open issues, non-semver tag, date-stamped site branch. Hardest T2 — schedule last in this phase. |

## Phase 4 — live content sources, multi-version site branches

Each publishes several versions from several branches. `version-bot` has to
reproduce the whole version set, so these are not one-shot migrations — treat
each as its own project.

| # | Repo | Status | Toolchain | Site branches | Note |
|---|---|---|---|---|---|
| 13 | [riscv-acpi-ffh](https://github.com/riscv-non-isa/riscv-acpi-ffh) | Not started | T2 | `v1.0.1-antora`, `v1.0.0-antora` | 2 versions. Carries the March revert (#23). Smallest multi-version case — use it to prove the pattern. |
| 14 | [riscv-sbi-doc](https://github.com/riscv-non-isa/riscv-sbi-doc) | Not started | T3 | `v3.0-antora`, `v2.0-antora`, `v1.0-antora` | 3 versions, 28 adoc. Carries the March revert (#259). Current tag `vv3.0-rc2` is malformed. |
| 15 | [riscv-iommu](https://github.com/riscv-non-isa/riscv-iommu) | Not started | T3 + pre-commit | `v20260222-antora`, `20250828-antora`, `20250620-antora`, `20240911-antora`, `20230605-antora` | 5 date-stamped versions, inconsistently prefixed. 17 MB. The org's most complex version story — do it once Phase 4 is proven twice. |

## Phase 5 — live content sources, bespoke toolchain

Published today, but with no template lineage to upgrade from. Each needs a
plan of its own before it gets a phase slot.

| # | Repo | Status | Toolchain | Note |
|---|---|---|---|---|
| 16 | [riscv-nexus-trace](https://github.com/riscv-non-isa/riscv-nexus-trace) | Not started | X — no Makefile | Publishes **three** components from one branch (`modules/ntrace`, `modules/connectors`, `modules/tci`). The template assumes one component per repo; decide whether this splits into three repos or the template grows multi-module support. 24 MB. |
| 17 | [riscv-elf-psabi-doc](https://github.com/riscv-non-isa/riscv-elf-psabi-doc) | Not started | X — no `docs-resources` submodule, legacy `build.yml` + artifact-reaper workflow | 92 open issues, 10 MB, heavy external contributor traffic. Most disruptive rebase in the org. |
| 18 | [riscv-rvv-intrinsic-doc](https://github.com/riscv-non-isa/riscv-rvv-intrinsic-doc) | Not started | X — no Makefile | 182 adoc files **generated** by `generator.yml`; 141 MB. The generator has to emit the `modules/` layout, so this is a generator change, not a repo migration. |

## Phase 6 — not yet on the site, T3

No `*-antora` branch, no site presence — so no bespoke branch to retire and no
drift to stop. Lower urgency than Phases 2–5 despite being structurally closer.
The four Vale-linted repos are the cleanest starting point.

| # | Repo | Status | Toolchain | Latest tag | Note |
|---|---|---|---|---|---|
| 19 | [riscv-microcontroller-subsystem](https://github.com/riscv-non-isa/riscv-microcontroller-subsystem) | Not started | T3 + pre-commit + Vale | — | Newest template generation; 7 adoc, 1 open issue. |
| 20 | [riscv-logic-analyzer-trace](https://github.com/riscv-non-isa/riscv-logic-analyzer-trace) | Not started | T3 + pre-commit + Vale | — | Same generation, 7 adoc, 1 open issue. |
| 21 | [riscv-instrumentation-trace](https://github.com/riscv-non-isa/riscv-instrumentation-trace) | Not started | T3 + pre-commit + Vale | — | Same generation, 7 adoc, 1 open issue. |
| 22 | [riscv-event-trace](https://github.com/riscv-non-isa/riscv-event-trace) | Not started | T3 + pre-commit + Vale | `v.01` | Same generation, 13 adoc. Malformed tag. |
| 23 | [riscv-hart-trace-interface](https://github.com/riscv-non-isa/riscv-hart-trace-interface) | Not started | T3 + pre-commit | v0.91 | Fast-track extracting a chapter from riscv-trace-spec — coordinate with #12. |
| 24 | [riscv-ap-tee-io](https://github.com/riscv-non-isa/riscv-ap-tee-io) | Not started | T3 | v0.4.0 | Active, 15 adoc. |
| 25 | [riscv-ap-tee](https://github.com/riscv-non-isa/riscv-ap-tee) | Not started | T3, no `dependencies/` | `vv0.6` | 16 MB, 38 open issues, malformed tag. |
| 26 | [riscv-toolchain-conventions](https://github.com/riscv-non-isa/riscv-toolchain-conventions) | Not started | T3 + pre-commit, no `dependencies/` | — | Not template-generated; shares the toolchain. Arguably "doc" mode, not spec mode. |
| 27 | [riscv-asm-manual](https://github.com/riscv-non-isa/riscv-asm-manual) | Not started | T3 + pre-commit, no `dependencies/` | v0.0.1 | Not template-generated. Manual, not a spec — candidate for template "doc" mode. |
| 28 | [riscv-c-api-doc](https://github.com/riscv-non-isa/riscv-c-api-doc) | Not started | T3 + pre-commit, no `dependencies/` | `v0.0.1-pre.b8d7880` | Not template-generated. Commit-hash tag. Also "doc" mode. |

## Phase 7 — not yet on the site, T2

| # | Repo | Status | Toolchain | Latest tag | Note |
|---|---|---|---|---|---|
| 29 | [riscv-swi](https://github.com/riscv-non-isa/riscv-swi) | Not started | T2 | — | 2 adoc — the smallest spec in the org. Good warm-up for a new migrator. |
| 30 | [riscv-rvm-csi](https://github.com/riscv-non-isa/riscv-rvm-csi) | Not started | T2 | — | 8 adoc; last pushed 2026-03-06, low activity. |
| 31 | [riscv-external-debug-security](https://github.com/riscv-non-isa/riscv-external-debug-security) | Not started | T2 | v0.7.5 | 15 adoc, active, 10 MB. |
| 32 | [riscv-iopmp](https://github.com/riscv-non-isa/riscv-iopmp) | Not started | T2 | `vDraft` | 29 adoc. Non-semver tag needs a decision. |

## No action — not documentation repos

| Repo | Status | Reason |
|---|---|---|
| [riscv-arch-test-reports](https://github.com/riscv-non-isa/riscv-arch-test-reports) | No action | **Archived**; last push 2024-12-02. |
| [riscv-device-tree-doc](https://github.com/riscv-non-isa/riscv-device-tree-doc) | No action | No AsciiDoc and no Makefile; a Python `check-against-linux.py` script only. |
| [riscv-server-soc-ts](https://github.com/riscv-non-isa/riscv-server-soc-ts) | No action | Test suite for Server SoC. Template-generated, but carries no specification source. |
| [.github](https://github.com/riscv-non-isa/.github) | No action | Org profile metadata. |

## Cross-cutting work, per phase

1. **Retiring a `*-antora` branch is a playbook change, not just a repo
   change.** Each migrated repo needs its `content.sources` entry in
   `riscv-admin/antora-dev.riscv.org` repointed from the frozen branch to the
   template-managed one, plus a `numbering_rules` entry — and the rule's
   `chapters: {start, end}` are **line numbers in that repo's `nav.adoc`**, not
   chapter numbers. Derive them from the PDF and translate at merge time. Then
   promote to prod.
2. **The multi-version repos (Phase 4) need a version-set decision first.**
   `riscv-iommu` alone publishes 5 versions across inconsistently prefixed
   date-stamped branches. Agree what the site should show before migrating,
   rather than mechanically reproducing what is there.
3. **Tag hygiene blocks `release-info.sh` in at least 9 repos**: `vv0.6`,
   `vv0.0.7`, `vv3.0-rc2`, `v.01`, `varch-review`, `vDraft`, `version1`,
   `v0.0.1-pre.b8d7880`, and the unprefixed `1.0` / `1.0.0`. Each needs an
   owner decision before its phase starts.
4. **Three repos are manuals or guides, not specifications**
   (riscv-asm-manual, riscv-c-api-doc, riscv-toolchain-conventions). They
   should land in the template's "doc" mode once that exists, not in spec mode
   — don't schedule them into a spec phase by default.
5. **Don't re-land the symlink layout.** Five repos were taken through it in
   March 2026 and four were reverted. Before migrating any repo, check for
   `120000` entries under `modules/ROOT/pages/` and for a stale
   `antora-refactor` branch — `git ls-tree -r <ref> | grep ^120000` — and
   remove both. Only riscv-acpi-rimt still ships them.
