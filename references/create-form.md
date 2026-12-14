# Create tab / launch form

**Docs:** [Create Tab Overview](https://support.ironcladapp.com/hc/en-us/articles/12250909237015-Create-Tab-Overview) · [Customize Launch Forms](https://support.ironcladapp.com/hc/en-us/articles/12403007165847-Customize-Launch-Forms-in-Workflow-Designer)

## Product rules (from docs)

- Create tab builds the launch form that feeds document tags and conditions.
- Phrase questions for the contract requester; set description and defaults thoughtfully.
- Use conditions for **Display question when** (default Always).
- Most questions default to Required; Counterparty Signer Name / Email (and Paper Source) stay required per product rules.
- Defaults cannot be set for Related Record or File Attachment types.
- Test dropdown/multi-select conditional options in Preview — if all options are hidden, launch submit can error ([Property Types](https://support.ironcladapp.com/hc/en-us/articles/12250969976599-Property-Types-in-Workflow-Designer)).

## Automation rules

1. Inventory sections and field-tag bindings before adding questions.
2. New questions needing an existing field: open question → **USE EXISTING** / **SEE ALL PROPERTIES** → pick property. Clear `Select property` / “not backed by a field” this way.
3. Same property can appear as **multiple** Create-form questions — edit **every** instance (exact Field Tag match).
4. Preview filled values are often **session samples**, not Create-form defaults. Confirm pollution via `Add a default value (optional)` before clearing.
5. Move questions between sections with the question **Move** control (portal lists SECTIONS) — not Data Manager.

## Question titles (Slate)

Question Title is a **Slate** contenteditable (`[aria-label="Question Title"]` with `data-slate-node`). Mid-DOM reads lie; **re-open after blur** to verify.

1. Expand all sections. Match form tags with **exact** `aria-label === '<Property Name> Field Tag'` inside `.question-set` (form column). Do not use loose `includes(prop)` (short names match longer ones). Read live aria; some labels have **double spaces** before `Field Tag`.
2. Select `.question-set` → click Question Title.
3. CDP replace: **Ctrl+A → Delete until empty → `Input.insertText(newTitle)` → Tab**. A single Backspace concatenates. Batch title edits, then **one** workflow Save.
4. After Save, re-open each instance. Agent/playbook guidance text may still show old wording — that is not the Question Title.
