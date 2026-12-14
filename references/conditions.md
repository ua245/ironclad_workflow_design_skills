# Local conditions

**Docs:** [Create a Local Condition](https://support.ironcladapp.com/hc/en-us/articles/42442188107031-Create-a-Local-Condition) · [Properties in Workflow Designer](https://support.ironcladapp.com/hc/en-us/articles/23989344290583-Properties-in-Workflow-Designer) (conditions driven by property values) · [Customize Launch Forms](https://support.ironcladapp.com/hc/en-us/articles/12403007165847-Customize-Launch-Forms-in-Workflow-Designer) (Display question when)

## Product rules (from docs)

- Local conditions live in the workflow configuration Attributes panel.
- Create via `+` → **Condition** → **Create new condition** → Name + Rules (properties, other conditions, formulas) → optional Description → **Save**.
- Requires Workflow Designer access.
- Condition names like `Property = Option 1` in the sidebar are **real conditions**, not drafting aides.

## Automation rules

1. Inventory `CONDITIONS (n)` first.
2. Add only missing rules. Name untitled conditions as `Property = Value` (e.g. `Region = EMEA`).
3. Wire document/form visibility to those conditions; do not rename existing conditions casually.
4. Rename via sidebar **More actions → Edit condition** (no standalone Rename). Menu may be portaled under `[role=menu]`.
5. Form questions: **Display question when** defaults to Always; point at a local condition when gating.
