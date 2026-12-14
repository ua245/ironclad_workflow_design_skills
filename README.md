# Ironclad Workflow Designer skill

Agent skill for operating [Ironclad](https://ironcladapp.com) **Workflow Designer** in a live browser session (CDP): inventory, properties, Create/launch-form binding, document tags, conditions, drafting-aide cleanup, Save/Publish.

## Install

Copy `SKILL.md` into your agent skills directory (for example `~/.grok/skills/ironclad-workflow-designer/SKILL.md` or the equivalent path for your agent host).

## Requirements

- Logged-in Brave (or Chromium) with remote debugging, typically `127.0.0.1:9222`
- Node 22+ and `chrome-remote-interface` for CDP scripts
- Never open company **Data Manager** from this skill — bind fields with **USE EXISTING** inside Workflow Designer only

## Scope

This repository publishes **generic** Workflow Designer operating rules only. Do not commit customer workflow ids, company path segments, playbook copy, brand lists, or session dumps from `/tmp/ironclad-agent/`.
