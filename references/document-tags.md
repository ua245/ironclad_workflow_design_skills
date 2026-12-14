# Document tab: tags and drafting cleanup

**Docs:** [Properties in Workflow Designer](https://support.ironcladapp.com/hc/en-us/articles/23989344290583-Properties-in-Workflow-Designer) (property tags in documents) · [Paper Source Overview](https://support.ironcladapp.com/hc/en-us/articles/12270323088791-Paper-Source-Overview) · [Field tag hover menu](https://support.ironcladapp.com/hc/en-us/articles/12293808461463-Q2-2021-Release-Notes)

## Mode split

| Goal | Mode | How |
|---|---|---|
| Insert / verify merge fields | **Tag** | Click property in sidebar or insert Field Tag; tags render as `.ic-field-tag` |
| Change contract prose / remove drafting aides | **Edit** | Click **Edit**, mutate editor so Save dirties, then Save |

DOM-only `innerHTML` / `textContent` patches often **do not dirty Save** and revert on remount. Prefer selection + input/execCommand paths that enable Save, then Save and re-read after remount.

Visible `.ic-field-tag` counts are reliable in **Tag** mode; **Edit** mode can report 0 tags even when tags exist — inventory after switching to Tag.

## Preserve vs strip

**Keep:** field tags / merge markers (`[propertyId_…]`, signer tags, `[if:…]` / condition markers); existing tagged properties and conditions.

**Strip only in Edit** (drafting aides): `OPTION 1` / `OPTION 2` / `OR OPTION …` headers; `[EXPLANATORY NOTE …]` / `EXPLANATORY NOTE`; `INSERT` placeholder instructions; wrapper brackets around aide text — **not** brackets that are real field/condition syntax.

Grepping the sidebar for `Option` false-positives on condition names; search the **editor body** only.

## Tag a document placeholder (reliable path)

Do **not** rely on create-from-selection alone (selection often lost; Save can look fine while the tag never lands).

1. Ensure the property/table already exists (see `properties.md`).
2. Document → **Tag** → select `[placeholder]` → right-click → **Add Property**.
3. Picker: search → **USE EXISTING** / in this configuration → click the property.
4. Confirm `.ic-field-tag` label and raw `[placeholder]` gone → workflow **Save**.

Hover field-tag menu can replace, format, or remove tags in-document (per release notes).

## Inventory

1. Compare sidebar properties vs `.ic-field-tag` labels on Document.
2. Missing property → Tag mode → place tag (do not leave unbound Field Tags).
3. Signer email may be form-only; do not invent document tags the template does not need.
4. After drafting-aide cleanup, re-inventory signer signature/date tags in Tag mode — Edit can make tags look missing.
