# Ironclad Workflow Designer skills

Agent skills for operating [Ironclad](https://ironcladapp.com) **Workflow Designer** via a live browser (CDP): inventory, properties, Create/launch form, document tags, conditions, Preview, Save/Publish.

## Layout

| Path | Role |
|---|---|
| `SKILL.md` | Parent router — hard rules + which sub-skill to load |
| `references/docs.md` | Ironclad Support documentation links utilised |
| `references/attach-and-save.md` | CDP attach, inventory, Save/Publish chrome |
| `references/properties.md` | Create / reuse / bind properties & tables |
| `references/create-form.md` | Launch form, Slate question titles, defaults |
| `references/document-tags.md` | Document Tag vs Edit, tagging path, drafting aides |
| `references/conditions.md` | Local conditions / Display question when |
| `references/preview-and-publish.md` | Preview mode and Publish gate |

## Install

Copy this folder to your agent skills directory, e.g.:

`~/.grok/skills/ironclad-workflow-designer/`

Keep any machine-specific workflow ids in a **local-only** file (not committed).

## Requirements

- Logged-in Brave/Chromium with remote debugging (`127.0.0.1:9222`)
- Node 22+ and `chrome-remote-interface` for CDP scripts
- Never open company **Data Manager** for binding — use **USE EXISTING** inside Workflow Designer

## Documentation

Canonical Support links live in [`references/docs.md`](references/docs.md). Start with:

- [Properties in Workflow Designer](https://support.ironcladapp.com/hc/en-us/articles/23989344290583-Properties-in-Workflow-Designer)
- [Customize Launch Forms](https://support.ironcladapp.com/hc/en-us/articles/12403007165847-Customize-Launch-Forms-in-Workflow-Designer)
- [Create a Local Condition](https://support.ironcladapp.com/hc/en-us/articles/42442188107031-Create-a-Local-Condition)
- [Preview Mode Overview](https://support.ironcladapp.com/hc/en-us/articles/13238689306519-Workflow-Designer-Preview-Mode-Overview)

## Scope

Generic Workflow Designer operating rules only. Do not commit customer workflow ids, company paths, playbook copy, brand lists, or `/tmp/ironclad-agent/` dumps.
