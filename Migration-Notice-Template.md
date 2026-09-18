# Migration notice — reusable email / issue text

**Status: draft for discussion.**

The text below is the standing notice sent to each specification repository
before its migration begins. It is written to work unchanged as either a GitHub
issue opened on the target repo or an email to its maintainers. Post it once per
repo, in the migration phase assigned on
[Template Upgrade Order](Template-Upgrade-Order) (`riscv`) or
[Non-ISA Template Upgrade Order](Non-ISA-Template-Upgrade-Order)
(`riscv-non-isa`).

Placeholders to fill per repo: `{{REPO}}`, `{{SPEC_SHORT}}`, `{{TARGET_DATE}}`,
`{{CONTACT}}`. To copy the raw Markdown rather than the rendered page, open this
page's **Edit** view.

---

**Subject / issue title:** Migrate `{{REPO}}` to the current `docs-spec-template` (ARC compliance + antora.riscv.org)

Hello `{{REPO}}` maintainers,

The RISC-V Documentation Task Group is bringing every specification repository
under `riscv/*` and `riscv-non-isa/*` onto the current version of
[`docs-spec-template`](https://github.com/riscv/docs-spec-template). This issue
is the notice for this repository; you'll see the same text in the other repos
in the same migration phase. Nothing is being changed without your review — the
work arrives as a pull request you approve or reject.

## Why this is happening

Three things changed underneath the old template, and they all landed on
specification repositories at once.

**1. ARC now rejects non-conforming submissions.** The Architecture Review
Committee requires every spec submitted for review to be a link to a GitHub tag
whose release carries a compiled PDF named
`<spec-short>-v<MAJOR>.<MINOR>-<YYYYMMDD>.pdf`, with a title page that matches
the filename and the tag. Submissions that don't meet that bar are turned away.
Repos still on the old template produce PDFs that do not meet it.

**2. This aligns every repository with the current RVI versioning policies and
procedures**, including the version-to-milestone mapping and the specification
development lifecycle documented at
<https://riscv.atlassian.net/wiki/spaces/TAXX/pages/165150894/Policies+Procedures#RISC-V_Spec_Dev_Table>.
After migration, a repo's lifecycle phase is a pure function of its version tag
— `v0.6` is development-complete, `v0.8` stabilized, `v0.9` frozen, `v0.99`
ratification-ready, `v1.0` ratified — so the PDF title page, the published HTML,
and `SPEC_STATE.md` can no longer disagree with each other or with policy.

**3. Specs are now published as HTML on antora.riscv.org.** The central Antora
playbook consumes each spec repo directly as a content source. The ARC Author
Guide requires the site version and the PDF version to match exactly, which only
works if both are generated from one source tree. The current template does
exactly that: your chapters live once, in `modules/ROOT/pages/`, and feed both
the PDF and the site.

The practical upshot for maintainers is that versioning stops being manual. Git
tags become the single authoritative record of version, and everything else —
the PDF filename, the title page, the revision line, the site version, the
milestone state file — is derived from the tag at build time.

## What changes in this repository

- `scripts/release-info.sh` becomes the single source of version and phase
  truth, with decimal (not semver) version comparison, so `v0.8` correctly sorts
  above `v0.61`.
- The PDF build emits an ARC-compliant filename and title page on every build,
  with no manual renaming.
- Chapter sources move into the Antora layout (`modules/ROOT/pages/`).
  `src/<spec>.adoc` becomes a thin assembler that includes those same pages to
  produce the PDF. This is a file move; the content is unchanged.
- CI gains a content-source check, a version bridge that stamps `antora.yml`
  from the tag, and a version bot that cuts routine `+0.01` releases for you.
  Milestone versions stay manual and maintainer-dispatched by design.
- Your repo also publishes its own GitHub Pages copy of the site — a standalone
  copy, not a replacement for antora.riscv.org. That's what the Pages setting
  under "What we need from you" is for.

## What does not change

- **Existing tags and releases are left alone.** The policy is forward-looking;
  no history is rewritten and no published artifact is retracted.
- Your content stays AsciiDoc, and your normal review and merge process is
  unaffected.
- Milestone transitions still require a maintainer to act. The automation cuts
  routine versions only, and refuses to cross a milestone gate on its own.

## What we need from you

1. **Confirm your spec's short name** (the `<spec-short>` that appears in PDF
   filenames) — for this repo we have `{{SPEC_SHORT}}`. Correct us if that's
   wrong.
2. **Two one-time repository settings**, both requiring admin rights on
   `{{REPO}}`:
   - **Settings → Actions → General → Workflow permissions** → *Allow GitHub
     Actions to create and approve pull requests*.
   - **Settings → Pages → Build and deployment → Source → GitHub Actions.**
     Whoever performs the migration owns this step, and it has to happen
     **before the first push to `main`** — `publish-site.yml` runs on every
     push, not just on release tags, so until Pages is on, each push leaves a
     failed run behind. Set the source *directly* to GitHub Actions: if it's set
     to "Deploy from a branch" first, GitHub queues its own built-in Pages
     build, which can finish after the Actions deployment and overwrite the site
     with the repository root — a live 404 from a workflow that reported
     success.

   The built-in `GITHUB_TOKEN` cannot create a Pages site (it's refused with
   `Resource not accessible by integration`), so this genuinely has to be done
   by hand, once, by someone with admin. If the migration PR is coming from the
   Doc TG and we don't have admin here, say so and we'll hand these two steps
   back to you along with the PR.
3. **Review and merge the migration PR** when it arrives.
4. **Tell us if now is a bad time.** If you're mid-freeze or heading into an ARC
   review, say so and we'll sequence around it rather than through it.

## Timeline

We're aiming to open the migration PR for this repo on or after
`{{TARGET_DATE}}`. Reply here with any objection, constraint, or scheduling
preference before then.

## Reference material

All of it lives in the template repository:

- [`ARC_SUBMISSION.md`](https://github.com/riscv/docs-spec-template/blob/main/ARC_SUBMISSION.md)
  — what ARC requires, verbatim, plus the conventions.
- [`MIGRATION.md`](https://github.com/riscv/docs-spec-template/blob/main/MIGRATION.md)
  — the full step-by-step checklist (Parts A, B, and C).
- [`ANTORA.md`](https://github.com/riscv/docs-spec-template/blob/main/ANTORA.md)
  — how the dual PDF + HTML build works and why it's designed this way.
- [`UPGRADING.md`](https://github.com/riscv/docs-spec-template/blob/main/UPGRADING.md)
  — how to pick up later template improvements afterward.

Questions, pushback, and "this doesn't fit our repo because…" are all welcome —
reply here or reach me at `{{CONTACT}}`. Several repos have quirks the generic
checklist doesn't cover, and we'd rather hear about them now than in the PR.

Thanks,
{{CONTACT}}
RISC-V Documentation Task Group

---

## Notes for whoever sends it

- **As a GitHub issue:** paste from "Hello" down, drop the subject line, and
  label it `migration` / `tooling`. Consider pinning it.
- **As an email:** keep the subject line and add the repo URL under the
  greeting, since recipients won't have the issue's context.
- **Careful with the word "phase."** In this notice it means a *lifecycle*
  phase (development-complete, stabilized, …). The upgrade-order pages use it
  for migration batches. Don't let the two blur in a reply.
- **For a repo that is documentation, not a ratification-track spec** (e.g.
  `riscv/docs-dev-guide`): replace the ARC paragraph and the lifecycle sentence
  in §2 with a note that the repo will run in **doc mode** — same build, same
  versioning from tags, minus the ratification layer (no Document State
  preface, no phase attributes, no `SPEC_STATE.md`). See the "Doc mode" section
  of `MIGRATION.md`.
- **For a repo already live on antora.riscv.org from a frozen `*-antora`
  branch:** add a sentence saying the migration also moves its content source
  back to `main`, so the published site stops lagging the repo. 18 of the 35
  `riscv-non-isa` repos are in this position.
- **For a repo on the superseded symlink layout** (`riscv-acpi-rimt`): say
  explicitly that the symlinked `modules/ROOT/pages/*` are replaced by real
  files, so nobody expects a no-op diff.
- **Keep the policy link intact** — it is the authority the whole effort rests
  on, and maintainers unfamiliar with the lifecycle table will follow it.
