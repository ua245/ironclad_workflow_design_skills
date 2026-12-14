# Preview and publish

**Docs:** [Workflow Designer Preview Mode Overview](https://support.ironcladapp.com/hc/en-us/articles/13238689306519-Workflow-Designer-Preview-Mode-Overview) · [Preview Mode (legacy)](https://support.ironcladapp.com/hc/en-us/articles/12269886610071-Workflow-Designer-Preview-Mode) · Save/Publish chrome in `attach-and-save.md`

## Preview (from docs)

- Enter via **Preview** (top right). Simulate form inputs for documents, roles, and data.
- Surfaces: left panel (forms) · Documents · Roles · Data.
- Use Preview to validate conditional dropdown options and generated document language before publishing.
- Preview URL is typically `…/workflow-designer/<id>/preview`. Exit with **Exit Preview**.
- Ignore any separate open Data Manager tab while in Preview; Preview’s **Data** tab is not Data Manager.

## Automation notes

1. Preview filled values (demo counterparties, leftover typed answers) are often session samples — not Create-form defaults. Confirm on Create via `Add a default value (optional)`.
2. After Preview checks, Exit Preview before further designer edits.
3. **Publish** only when the user asks. `Unpublished changes` + Save disabled = draft saved, not published — report that clearly.
