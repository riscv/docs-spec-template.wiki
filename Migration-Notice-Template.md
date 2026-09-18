# Migration notice — reusable email / issue text

**Status: draft for discussion.**

The text below is the standing notice sent to each specification repository before its migration begins. It is written to work unchanged as either a GitHub issue opened on the target repo or an email to its maintainers. Post it once per repo, in the migration phase assigned on [[Template Upgrade Order](https://chatgpt.com/c/Template-Upgrade-Order)](Template-Upgrade-Order) (`riscv`) or [[Non-ISA Template Upgrade Order](https://chatgpt.com/c/Non-ISA-Template-Upgrade-Order)](Non-ISA-Template-Upgrade-Order) (`riscv-non-isa`).

**Placeholders to fill per repo:** `{{REPO}}`, `{{SPEC_SHORT}}`, `{{CONTACT}}`

To copy the raw Markdown rather than the rendered page, open this page's **Edit** view.

---

**Subject / issue title:** Migrate `{{REPO}}` to the current `docs-spec-template` for ARC compliance

Hello `{{REPO}}` maintainers,

The RISC-V Documentation Task Group is updating specification repositories under `riscv/*` and `riscv-non-isa/*` to the current version of [`[docs-spec-template](https://github.com/riscv/docs-spec-template)`](https://github.com/riscv/docs-spec-template).

**The Documentation Task Group will perform the migration work for this repository.** You will receive a pull request containing the changes for your team to review and approve. We will handle the repository changes and migration; we ask the maintainers to complete the required repository settings, review the PR, and approve and merge it.

## Why is this happening?

There are three main reasons for moving repositories to the current template.

**1. ARC now requires compliant submission artifacts.** The Architecture Review Committee requires every spec submitted for review to be a link to a GitHub tag whose release carries a compiled PDF named `<spec-short>-v<MAJOR>.<MINOR>-<YYYYMMDD>.pdf`, with a title page that matches the filename and the tag. Repositories using the old template may produce PDFs that do not meet these requirements.

**2. The current template aligns repositories with RISC-V versioning policies and procedures.** This includes the version-to-milestone mapping and the specification development lifecycle documented in the [[RISC-V Specification Development Table](https://riscv.atlassian.net/wiki/spaces/TAXX/pages/165150894/Policies+Procedures#RISC-V_Spec_Dev_Table)](https://riscv.atlassian.net/wiki/spaces/TAXX/pages/165150894/Policies+Procedures#RISC-V_Spec_Dev_Table).

After migration, the Git tag becomes the authoritative source for the specification version and lifecycle phase. The PDF title page, published HTML, and `SPEC_STATE.md` are generated from that information, keeping them consistent with each other and with RISC-V policy.

**3. Specifications are now published as HTML on docs.riscv.org.** The central Antora site consumes each specification repository directly as a content source. The current template is designed so that the same source content produces both the PDF and the HTML site.

The result is a simpler publishing workflow: the Git tag establishes the version, and the build system derives the PDF filename, title page, revision information, site version, and milestone state from it.

## What will change in this repository?

The Documentation Task Group will make the necessary changes as part of the migration. Depending on the current structure of the repository, these may include:

* `scripts/release-info.sh` becomes the source of truth for the specification version and lifecycle phase, using decimal version comparison so that versions such as `v0.8` correctly sort above `v0.61`.
* The PDF build generates an ARC-compliant filename and title page automatically, eliminating manual renaming.
* Content moves into the Antora layout under `modules/ROOT/pages/`.
* If the specification is currently contained in a single large `.adoc` file, the migration may split that content into separate topic or chapter files. This makes the content easier to publish, navigate, and maintain in the Antora site. **The content itself is not being rewritten as part of this migration.**
* `src/<spec>.adoc` becomes a thin assembler that brings the Antora page files together for the PDF build.
* CI gains content-source checks, a version bridge that stamps `antora.yml` from the tag, and a version bot that creates routine `+0.01` releases. Milestone versions remain manual and maintainer-dispatched.
* The repository will also publish its own GitHub Pages copy of the documentation. This is a standalone copy and does not replace the central site at docs.riscv.org.

## What will not change?

* **Existing tags and releases will remain unchanged.** No history will be rewritten and no published artifact will be retracted.
* Your source content remains AsciiDoc.
* The migration does not change your normal review and merge process.
* Milestone transitions remain under maintainer control. Automation will create routine versions but will not advance a specification across a milestone gate.

## What we need from you

There are a few things we need the repository maintainers to take care of:

1. **Confirm the specification short name.**
   The `<spec-short>` used in generated PDF filenames is currently set to `{{SPEC_SHORT}}`. Please let us know if this is incorrect.

2. **Update two one-time repository settings.**
   These settings require repository admin access to `{{REPO}}`:

   * **Settings → Actions → General → Workflow permissions** → enable **Allow GitHub Actions to create and approve pull requests**.
   * **Settings → Pages → Build and deployment → Source** → select **GitHub Actions**.

   The Pages setting should be updated before the migration changes are pushed to `main`. The `publish-site.yml` workflow runs on every push, not only on release tags.

   Please set the Pages source directly to **GitHub Actions** rather than first selecting **Deploy from a branch**. GitHub's built-in Pages build can otherwise run alongside the Actions deployment and potentially overwrite the generated site.

   These settings require repository-admin access and cannot be completed by the migration workflow. If the Documentation Task Group does not have the required access, please let us know and we will leave these steps for your team.

3. **Review the migration PR.**
   We will open a PR containing the migration changes. Please review the changes, raise any questions or concerns, and approve and merge the PR when you are satisfied with the migration.

4. **Let us know about repository-specific concerns.**
   If your repository is in a freeze, preparing for an ARC review, or has another constraint that could affect the migration, please let us know. We can work with you to make sure the migration does not interfere with your current work.

## Reference material

The migration documentation is available in the [`[docs-spec-template](https://github.com/riscv/docs-spec-template)`](https://github.com/riscv/docs-spec-template) repository:

* [`[ARC_SUBMISSION.md](https://github.com/riscv/docs-spec-template/blob/main/ARC_SUBMISSION.md)`](https://github.com/riscv/docs-spec-template/blob/main/ARC_SUBMISSION.md) — ARC submission requirements and conventions.
* [`[MIGRATION.md](https://github.com/riscv/docs-spec-template/blob/main/MIGRATION.md)`](https://github.com/riscv/docs-spec-template/blob/main/MIGRATION.md) — the complete migration checklist.
* [`[ANTORA.md](https://github.com/riscv/docs-spec-template/blob/main/ANTORA.md)`](https://github.com/riscv/docs-spec-template/blob/main/ANTORA.md) — how the PDF and HTML builds work together.
* [`[UPGRADING.md](https://github.com/riscv/docs-spec-template/blob/main/UPGRADING.md)`](https://github.com/riscv/docs-spec-template/blob/main/UPGRADING.md) — how to adopt future template improvements.

Questions, concerns, and "this doesn't fit our repository because..." are all welcome. Several repositories have quirks that the generic migration process may not cover, and we'd rather hear about them before the PR is opened.

Thanks,

`{{CONTACT}}`
RISC-V Documentation Task Group

---

## Notes for whoever sends it

* **As a GitHub issue:** paste from "Hello" down, drop the subject line, and label it `migration` / `tooling`. Consider pinning it.
* **As an email:** keep the subject line and add the repository URL under the greeting, since recipients won't have the issue's context.
* **Be clear about ownership:** the Documentation Task Group performs the migration. Repository maintainers are responsible for the required repository settings and for reviewing, approving, and merging the migration PR.
* **Careful with the word "phase."** In this notice it means a *lifecycle* phase (development-complete, stabilized, etc.). The upgrade-order pages use it for migration batches. Don't let the two blur in a reply.
* **For a repo that is documentation, not a ratification-track spec** (e.g. `riscv/docs-dev-guide`): replace the ARC paragraph and the lifecycle sentence in §2 with a note that the repo will run in **doc mode** — same build, same versioning from tags, minus the ratification layer (no Document State preface, no phase attributes, no `SPEC_STATE.md`). See the "Doc mode" section of `MIGRATION.md`.
* **For a repo already live on antora.riscv.org from a frozen `*-antora` branch:** add a sentence saying the migration also moves its content source back to `main`, so the published site stops lagging the repo. 18 of the 35 `riscv-non-isa` repos are in this position.
* **For a repo on the superseded symlink layout** (`riscv-acpi-rimt`): say explicitly that the symlinked `modules/ROOT/pages/*` are replaced by real files, so nobody expects a no-op diff.
* **Keep the policy link intact** — it is the authority for the lifecycle and versioning requirements.