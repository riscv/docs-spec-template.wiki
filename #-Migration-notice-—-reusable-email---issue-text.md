**Status: draft for discussion**

The text below is the standard notice for each specification repository before its migration begins. It can be used as either a GitHub issue on the target repository or an email to its maintainers.

Post it once per repository during the migration phase listed in [[Template Upgrade Order](https://github.com/riscv/docs-spec-template/wiki/Template-Upgrade-Order)](https://github.com/riscv/docs-spec-template/wiki/Template-Upgrade-Order) (`riscv`) or [[Non-ISA Template Upgrade Order](https://github.com/riscv/docs-spec-template/wiki/Non-ISA-Template-Upgrade-Order)](https://github.com/riscv/docs-spec-template/wiki/Non-ISA-Template-Upgrade-Order) (`riscv-non-isa`).

**Placeholders:** `{{REPO}}`, `{{SPEC_SHORT}}`, `{{TARGET_DATE}}`, `{{CONTACT}}`

To copy the raw Markdown, open this page's **Edit** view.

---

**Subject / issue title:** Migrate `{{REPO}}` to the current `docs-spec-template`

Hello `{{REPO}}` maintainers,

The RISC-V Documentation Task Group is updating specification repositories under `riscv/*` and `riscv-non-isa/*` to the current version of [`[docs-spec-template](https://github.com/riscv/docs-spec-template)`](https://github.com/riscv/docs-spec-template).

This notice is specific to your repository. The migration will come as a pull request for you to review and merge — **nothing will be changed in your repository without your approval.**

## Why are we doing this?

There are three main reasons for the update:

### 1. ARC submission requirements

The Architecture Review Committee (ARC) now requires specifications submitted for review to use a GitHub tag whose release includes a compiled PDF with the required filename and matching title page.

The current template generates this information automatically, including the ARC-compliant PDF filename and title page. Repositories using the older template may not meet these requirements.

### 2. Consistent versioning and specification state

The migration brings each repository into alignment with the current RISC-V versioning policies and procedures, including the version-to-milestone mapping and specification development lifecycle documented in the [[RISC-V Specification Development Table](https://riscv.atlassian.net/wiki/spaces/TAXX/pages/165150894/Policies+Procedures#RISC-V_Spec_Dev_Table)](https://riscv.atlassian.net/wiki/spaces/TAXX/pages/165150894/Policies+Procedures#RISC-V_Spec_Dev_Table).

After migration, the Git tag becomes the authoritative source for the specification version and lifecycle phase. The PDF title page, published HTML, and `SPEC_STATE.md` are generated from that information, keeping them consistent with one another and with RISC-V policy.

### 3. Publishing specifications as HTML

Specifications are now also published as HTML on [[antora.riscv.org](https://antora.riscv.org/)](https://antora.riscv.org/).

The current template is designed to generate both the PDF and HTML from the same source content. Your chapters live in the Antora layout under `modules/ROOT/pages/`, and that content is used for both outputs.

**The goal is simple: version the specification once, and let the build system take care of the rest.**

## What will change in your repository?

The migration will:

* Make `scripts/release-info.sh` the source of truth for the specification version and lifecycle phase.
* Generate an ARC-compliant PDF filename and title page automatically.
* Move chapter sources into the Antora layout under `modules/ROOT/pages/`. The existing content will remain unchanged; this is primarily a change to the file structure.
* Add CI checks for the content source and version information.
* Automatically populate the Antora configuration from the Git tag.
* Enable a version bot to create routine `+0.01` releases. Milestone versions will continue to require a maintainer to initiate them.
* Publish a standalone GitHub Pages version of the documentation for the repository. This is separate from the central site at antora.riscv.org.

## What will not change?

* **Existing tags and releases will not be changed.** No history will be rewritten and no published artifact will be removed.
* Your source content remains AsciiDoc.
* Your existing review and merge process remains unchanged.
* Milestone transitions remain under maintainer control. Automation will not advance a specification across a milestone gate.

## What we need from you

There are a few things we need from the repository maintainers:

1. **Confirm the specification short name.**
   We currently have `<spec-short>` set to `{{SPEC_SHORT}}`, which is used in generated PDF filenames. Please let us know if this is incorrect.

2. **Update two repository settings.**
   These settings require repository admin access:

   * **Settings → Actions → General → Workflow permissions:** enable **Allow GitHub Actions to create and approve pull requests**.
   * **Settings → Pages → Build and deployment → Source:** select **GitHub Actions**.

   The Pages setting needs to be updated **before the first push to `main`**. The site's publishing workflow runs on every push, not only on release tags.

   If the Documentation Task Group is handling the migration but does not have admin access to the repository, let us know. We can leave these two steps for your team to complete.

3. **Review and merge the migration PR** when it arrives.

4. **Let us know about any scheduling concerns.**
   If the repository is in a freeze, preparing for an ARC review, or has another reason the migration should be delayed, please tell us before the target date.

## Timeline

We are currently planning to open the migration PR for this repository on or after **`{{TARGET_DATE}}`**.

Please reply with any questions, concerns, or scheduling constraints before then.

## Reference material

The migration documentation is available in the [`[docs-spec-template](https://github.com/riscv/docs-spec-template)`](https://github.com/riscv/docs-spec-template) repository:

* [`[ARC_SUBMISSION.md](https://github.com/riscv/docs-spec-template/blob/main/ARC_SUBMISSION.md)`](https://github.com/riscv/docs-spec-template/blob/main/ARC_SUBMISSION.md) — ARC requirements and conventions.
* [`[MIGRATION.md](https://github.com/riscv/docs-spec-template/blob/main/MIGRATION.md)`](https://github.com/riscv/docs-spec-template/blob/main/MIGRATION.md) — the complete migration checklist.
* [`[ANTORA.md](https://github.com/riscv/docs-spec-template/blob/main/ANTORA.md)`](https://github.com/riscv/docs-spec-template/blob/main/ANTORA.md) — how the PDF and HTML builds work together.
* [`[UPGRADING.md](https://github.com/riscv/docs-spec-template/blob/main/UPGRADING.md)`](https://github.com/riscv/docs-spec-template/blob/main/UPGRADING.md) — how to adopt future template updates.

Questions and feedback are welcome. If something about your repository doesn't fit the standard migration process, please let us know before the PR is opened. We'd much rather account for repository-specific requirements up front than discover them during the migration.

Thanks,

`{{CONTACT}}`
RISC-V Documentation Task Group

---

## Notes for whoever sends it

### GitHub issue

Paste the content beginning with **Hello**. Remove the subject/issue title and add the `migration` / `tooling` labels. Consider pinning the issue if appropriate.

### Email

Keep the subject line and add the repository URL beneath the greeting.

### Terminology

Be careful with the word **phase**. In this notice, it refers to a specification's **lifecycle phase** (development-complete, stabilized, frozen, etc.). The upgrade-order pages use **phase** to describe migration batches. Avoid mixing the two when discussing the schedule.

### Documentation-only repositories

For repositories that contain documentation rather than a ratification-track specification (for example, `riscv/docs-dev-guide`), replace the ARC and lifecycle material above with a note explaining that the repository will use **doc mode**.

Doc mode uses the same build and tag-based versioning but does not include the ratification layer: there is no Document State preface, phase attributes, or `SPEC_STATE.md`.

See the **Doc mode** section of `MIGRATION.md` for details.

### Repositories already using an `*-antora` branch

For repositories currently publishing from a frozen `*-antora` branch, explain that the migration will also move the content source back to `main`. This ensures that the published site stays aligned with the repository's primary branch.

### Repositories using the superseded symlink layout

For repositories such as `riscv-acpi-rimt`, call out that the existing symlinked `modules/ROOT/pages/*` files will be replaced with real files. This helps maintainers understand why the migration PR contains more than a simple configuration change.

### Policy reference

Keep the [[RISC-V Specification Development Table](https://riscv.atlassian.net/wiki/spaces/TAXX/pages/165150894/Policies+Procedures#RISC-V_Spec_Dev_Table)](https://riscv.atlassian.net/wiki/spaces/TAXX/pages/165150894/Policies+Procedures#RISC-V_Spec_Dev_Table) link in the notice. It is the authoritative reference for the lifecycle and versioning policy.