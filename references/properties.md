# Properties (Workflow Designer)

**Docs:** [Properties in Workflow Designer](https://support.ironcladapp.com/hc/en-us/articles/23989344290583-Properties-in-Workflow-Designer) · [Create a Property](https://support.ironcladapp.com/hc/en-us/articles/42540429781271-Create-a-Property) · [Edit a Property](https://support.ironcladapp.com/hc/en-us/articles/42540370799383-Edit-a-Property) · [Property Types](https://support.ironcladapp.com/hc/en-us/articles/12250969976599-Property-Types-in-Workflow-Designer)

## Product rules (from docs)

- Properties store contract data: forms → documents → conditions → formulas → records.
- **Reuse** existing properties before creating new ones (schema hygiene).
- **Data type cannot be changed after save.** Creating a replacement type requires admin Data Manager work — out of scope for this skill’s click path; do not open Data Manager to “fix” a type unless the user explicitly asks for that admin path.
- Only admins can edit existing property names, descriptions, formulas, and visibility; changes apply retroactively ([Edit a Property](https://support.ironcladapp.com/hc/en-us/articles/42540370799383-Edit-a-Property)).
- Color indicators: green standard · blue company signer · purple counterparty signer · yellow assigned to signer · red config error. Yellow **tags** ≠ yellow **warning badge**.

## Automation rules

1. Inventory Create questions and property bindings before adding anything.
2. Bind unbound form/document tags with **USE EXISTING** / **SEE ALL PROPERTIES** inside Workflow Designer — never via Data Manager.
3. Reuse properties; do not invent duplicates for the same concept.
4. Prefer type-compatible existing properties when binding.

## Create a property (reliable path)

`+` (Add property, table, or condition) → **Property** opens a **USE EXISTING** picker first (not the create form).

1. Prefer **USE EXISTING** when a matching company property appears (`in N configurations`).
2. Otherwise **Create new property** → set **Name** + **Data type** (both required; Save stays disabled until set) → **Save**.
3. Toast `Created '…' successfully` + PROPERTIES count bump = success. Edit panel may stay open — **Cancel** to return to the list.
4. On name-already-exists: distinct suffix (e.g. `(Doc)` / `(Form)`) or USE EXISTING.
5. **Tables**: `+` → **Table** for repeating fill-ins. TABLES (n) appears under Attributes. Adding a table to the Create form is separate from creating the Attributes table.

## Data Manager (cited, not used)

Schema planning and picklists often live in Data Manager ([Plan Your Data](https://support.ironcladapp.com/hc/en-us/articles/23952888397335-Plan-Your-Data-in-Ironclad), [Select Lists](https://support.ironcladapp.com/hc/en-us/articles/42352486307607-Create-Single-Select-Lists-and-Multi-Select-Lists-in-Data-Manager)). This skill **does not navigate there** for binding or day-to-day Workflow Designer edits.
