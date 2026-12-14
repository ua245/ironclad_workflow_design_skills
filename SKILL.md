---
name: ironclad-workflow-designer
description: >
  Operate Ironclad Workflow Designer in a live browser session: inventory,
  properties, launch-form binding, document tags, conditions, drafting-aide
  cleanup, Save/Publish. Use when the user mentions Ironclad, Workflow Designer,
  field tags, launch form, Ironclad conditions, USE EXISTING, or /ironclad-workflow-designer.
  Never open Data Manager. Prefer Brave CDP on :9222 over fresh Playwright.
---

# Ironclad Workflow Designer

Drive the open Workflow Designer session. Additive only unless the user explicitly asks to delete.

## Hard rules

1. **Never open or activate Data Manager** (`/settings/company/data-manager`). If that tab exists in Brave, ignore it. Bind fields with **USE EXISTING** / **SEE ALL PROPERTIES** inside Workflow Designer only.
2. **Do not delete** existing properties, questions, tags, conditions, or documents unless the user explicitly orders a delete.
3. **WebFetch `ironcladapp.com` returns 403** — use the live browser session only.
4. Prefer the **logged-in Brave** session. Attach via CDP `127.0.0.1:9222`. With many tabs, use `chrome-remote-interface` against the `workflow-designer/<id>` page target — not Playwright `connectOverCDP` alone, and not a fresh Chromium profile.
5. Work dir for scripts/dumps: `/tmp/ironclad-agent/` (and `scan/`). Do not commit session dumps, screenshots, or customer workflow content from that directory.

## Attach checklist

```bash
curl -s http://127.0.0.1:9222/json/list | python3 -c "
import json,sys
for t in json.load(sys.stdin):
  u=t.get('url',''); 
  if 'workflow-designer' in u: print(t['id'], u[:140])
"
```

- Target URL must contain `workflow-designer/` (not `data-manager`).
- `CDP.Activate` that page before clicks.
- If CDP is down: relaunch Brave with `--remote-debugging-port=9222 --remote-allow-origins=* --restore-last-session` under the user display.
- Discover the active workflow from the open tab (title + URL id). Do not hard-code customer workflow names, company ids, or playbook copy into this skill.

## Designer model

Tabs (top): **Document · Create · Review · Sign · Archive**.

| Surface | Job |
|---|---|
| Document | Template body; **Tag** inserts property/signer tags; **Edit** changes plain text |
| Create | Launch form questions ↔ properties; local conditions |
| Review / Sign / Archive | Lifecycle steps — do not strip existing config |

Sidebar (Document): **PROPERTIES (n)**, signer groups, **CONDITIONS (n)**. Condition names like `Property = Option 1` are **real conditions**, not drafting aides.

Chrome status strings:

- `All changes saved` + Save disabled → dirty buffer clean
- `Unpublished changes` + Publish enabled → saved draft differs from published
- `Unsaved changes` / title `*` → must Save before relying on persistence
- Badge `3` (or similar) often = signer-assignment warnings; leave unless asked
- Save’s disabled state is often the CSS class `disabled`, not `button.disabled` — check the class (and status text), not only the HTML attribute
- Body text matching `/Reconnecting/i` is usually the **Agent** panel textarea placeholder (`Message the agent`), not a live websocket outage — close the agent panel; do not block edits on that string

## Mode split (Document)

| Goal | Mode | How |
|---|---|---|
| Insert / verify merge fields | **Tag** | Click property in sidebar or insert Field Tag; tags render as `.ic-field-tag` |
| Change contract prose / remove drafting aides | **Edit** | Click **Edit**, mutate editor content so Save dirties, then Save |

DOM-only `innerHTML` / `textContent` patches often **do not dirty Save** and revert on remount. Prefer editor selection + input/execCommand paths that enable Save, then click Save and re-read after remount.

### Preserve vs strip

**Keep**

- Field tags / merge markers (`[propertyId_…]`, signer `*` tags, `[if:…]` / condition markers)
- Existing tagged properties and conditions

**Strip only in Edit** (drafting aides)

- `OPTION 1` / `OPTION 2` / `OR OPTION …` instructional headers
- `[EXPLANATORY NOTE …]` / `EXPLANATORY NOTE`
- `INSERT` placeholder instructions
- Wrapper brackets around aide text — **not** brackets that are real field/condition syntax

Grepping the sidebar for `Option` will false-positive on condition names; search the **editor body** only.

## Properties & Create form

1. Inventory Create questions and property bindings before adding anything.
2. New questions that need an existing field: open the question → **USE EXISTING** / **SEE ALL PROPERTIES** → pick the property. Clear `Select property` / “not backed by a field” errors this way — never via Data Manager.
3. Property **type is immutable after save**; do not “fix type” by recreating unless the user asks.
4. Reuse properties; do not invent duplicate properties for the same concept.
5. The same property can appear as **multiple** Create-form questions — inventory and edit **every** form instance (exact Field Tag match), not only the first hit.
6. Preview filled values (demo counterparties, leftover typed answers) are often **Preview session samples**, not Create-form defaults. Confirm pollution on Create via `Add a default value (optional)` before clearing.

### Question titles (Create / Launch Form)

Question Title is a **Slate** contenteditable (`[aria-label="Question Title"]` with `data-slate-node`). DOM mid-reads lie; **re-open the question after blur** to verify.

1. Expand all sections. Match form tags with **exact** `aria-label === '<Property Name> Field Tag'` inside `.question-set` (x in the form column). Do not use loose `includes(prop)` — shorter names can match longer ones (e.g. `Number of Days` vs `Dispute Number of Days`). Read live aria strings; some names have **double spaces** before `Field Tag`.
2. Select the `.question-set` card → click the Question Title control.
3. Replace text via real CDP input: **Ctrl+A → Delete/Backspace until empty → `Input.insertText(newTitle)` → Tab** to blur. A single Backspace only removes one character and concatenates. Prefer batching all title edits, then **one** workflow Save (unless the user asks otherwise or Save never dirties).
4. After Save, re-open each instance and confirm the title string. Agent/playbook guidance text may still mention old wording — that is not the Question Title.

### Create a property (reliable path)

`+` (Add property, table, or condition) → **Property** opens a **USE EXISTING** picker (company library), not the form yet.

1. Prefer **USE EXISTING** when a matching company property appears (`in N configurations`).
2. Otherwise **Create new property** → set **Name** + **Data type** (required; Save stays disabled until both are set) → **Save**.
3. Toast `Created '…' successfully` + PROPERTIES count bump = success. Edit panel may stay open — **Cancel** to return to the list.
4. On `A property named '…' already exists`, pick a different name (e.g. suffix `(Doc)` / `(Form)`) or USE EXISTING.
5. **Tables**: `+` → **Table** for repeating fill-ins (e.g. repeating category rows). TABLES (n) appears under Attributes.

### Tag a document placeholder

Do **not** rely on create-from-selection alone (selection is often lost; Save can look fine while the tag never lands).

1. Ensure the property/table already exists (steps above).
2. Document → **Tag** → select the `[placeholder]` text → right-click → **Add Property**.
3. In the picker: search → **USE EXISTING** / in this configuration → click the property.
4. Confirm `.ic-field-tag` shows the label and the raw `[placeholder]` is gone → workflow **Save**.

## Conditions

1. Inventory `CONDITIONS (n)` first.
2. Add only missing rules. New untitled conditions → **Edit condition** → name as `Property = Value` (e.g. `Region = EMEA`).
3. Wire document/form visibility to those conditions; do not rename existing conditions casually.
4. Conditions are renamed via sidebar **More actions → Edit condition** (no standalone Rename). Menu content may be portaled under `[role=menu]`.

## Tags

1. On Document, compare sidebar properties vs `.ic-field-tag` labels.
2. Missing property → Tag mode → place tag from the property (select the property; do not leave unbound Field Tags).
3. Signer email may be form-only; do not invent document tags the template does not need.

## Save / Publish

1. After a durable edit batch: confirm Save is clickable (CSS class not `disabled`, or status shows `Unsaved changes`) → click **Save** → confirm `All changes saved` or clean `Unpublished changes` (Save class disabled again). Prefer **one Save at the end** of a Create-form title/default pass.
2. **Publish** only when the user asks. `Unpublished changes` with Save disabled means draft is saved but not published — report that clearly as the version state.
3. Re-inventory after Save (tag count, drafting leftovers, warning badge). Remount/re-open is the source of truth for Slate title persistence.

## Standard inventory (run first / after changes)

Capture to `/tmp/ironclad-agent/scan/` (local only; never push customer dumps):

- `url`, workflow title, active tab
- Save/Publish disabled flags; `All changes saved` / `Unsaved` / `Unpublished changes`
- `PROPERTIES (n)`, `CONDITIONS (n)`, `.ic-field-tag` count + unique labels
- Editor drafting counts: `\bOPTION\b`, `\bINSERT\b`, `EXPLANATORY` in editor text only
- Warning badge numbers / error text if open

Do not click into Data Manager during inventory.

## Output

Report: active tab, saved vs unpublished, props/conditions/tag counts, drafting leftovers, warnings, and exactly what changed. No invented metrics. Do not paste customer contract text, brand lists, or company-specific playbook content into shared skill repos.
