---
name: ironclad-workflow-designer
description: >
  Operate Ironclad Workflow Designer in a live browser session: inventory,
  properties, launch-form binding, document tags, conditions, drafting-aide
  cleanup, Preview, Save/Publish. Use when the user mentions Ironclad, Workflow
  Designer, field tags, launch form, Ironclad conditions, USE EXISTING, or
  /ironclad-workflow-designer. Never open Data Manager. Prefer Brave CDP on
  :9222. Load matching references/ sub-skills for the task.
---

# Ironclad Workflow Designer

Drive the open Workflow Designer session. Additive only unless the user explicitly asks to delete.

**Never open Data Manager.** Bind with **USE EXISTING** / **SEE ALL PROPERTIES** inside Workflow Designer only.

## Load sub-skills (read before acting)

| Task | Read |
|---|---|
| Any Ironclad WD work | `references/docs.md` (Support links) + `references/attach-and-save.md` |
| Create / reuse / bind properties or tables | `references/properties.md` |
| Launch form, sections, question titles, defaults | `references/create-form.md` |
| Document Tag / Edit, drafting-aide strip | `references/document-tags.md` |
| Local conditions / Display question when | `references/conditions.md` |
| Preview edge cases / Publish | `references/preview-and-publish.md` |

Read only the files needed for the current request. Prefer Support URLs in `references/docs.md` when product rules are unclear.

## Designer model

Tabs: **Document · Create · Review · Sign · Archive**.

| Surface | Job |
|---|---|
| Document | Template; **Tag** = merge fields; **Edit** = prose / strip drafting aides |
| Create | Launch form ↔ properties; local display conditions |
| Review / Sign / Archive | Lifecycle — do not strip existing config |

Sidebar: **PROPERTIES (n)**, signer groups, **CONDITIONS (n)**.

## Default session

Discover the open `workflow-designer/<id>` tab via CDP. Do not hard-code customer workflow names or company ids in this published skill. Machine-local defaults (if any) belong in an untracked local file, not this repo.
