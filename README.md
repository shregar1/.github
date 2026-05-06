# shregar1/.github

Account-level config for every repo I create.

## Workflow templates

The starter workflows under `workflow-templates/` show up under
**Actions → New workflow → "By shregar1"** in any new repo I create.
They all default to `workflow_dispatch`-only triggers — Actions never
auto-run on push, schedule, or PR. I trigger them explicitly from the
UI or `gh workflow run`.

Templates:

- **Manual CI** — language-agnostic skeleton.
- **Manual Deploy** — skeleton with an environment picker.
- **Manual Rust CI** — fmt + clippy + test for a Cargo workspace.
- **Manual Node CI** — lint + typecheck + test + build for Node/TS.

To use one in a new repo: open the **Actions** tab, scroll to "By shregar1",
pick a template, commit it.
