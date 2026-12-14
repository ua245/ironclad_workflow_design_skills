# Attach (CDP) and Save / Publish

Docs: see `docs.md` Preview + Properties articles for product Save/Publish semantics. This file is browser automation.

## Hard rules (session)

1. Never open or activate Data Manager (`/settings/company/data-manager`). Ignore that tab if present.
2. Do not delete properties, questions, tags, conditions, or documents unless the user explicitly orders a delete.
3. WebFetch to `ironcladapp.com` returns 403 — use the live browser only.
4. Prefer logged-in Brave. Attach via CDP `127.0.0.1:9222` with `chrome-remote-interface` to the `workflow-designer/<id>` **page** target — not Playwright `connectOverCDP` alone, not a fresh Chromium profile.
5. Work dir for scripts/dumps: `/tmp/ironclad-agent/` (and `scan/`). Never commit customer dumps.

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
- If CDP is down: relaunch Brave with `--remote-debugging-port=9222 --remote-allow-origins=* --restore-last-session`.
- Discover the active workflow from the open tab (title + URL id). Do not hard-code customer workflow names or company ids into shared skills.

## Chrome status

- `All changes saved` + Save disabled → dirty buffer clean
- `Unpublished changes` + Publish enabled → saved draft differs from published
- `Unsaved changes` / title `*` → must Save before relying on persistence
- Badge numbers often = signer-assignment warnings; leave unless asked
- Save’s disabled state is often CSS class `disabled`, not `button.disabled` — check class + status text
- Body `/Reconnecting/i` is usually the **Agent** panel textarea placeholder — close the agent panel; do not block on it

## Save / Publish

1. After a durable edit batch: confirm Save is clickable → click **Save** → confirm `All changes saved` or clean `Unpublished changes`. Prefer **one Save at the end** of a Create-form title/default pass.
2. **Publish** only when the user asks.
3. Remount/re-open is the source of truth after Slate title edits.

## Standard inventory

Capture locally to `/tmp/ironclad-agent/scan/`:

- `url`, workflow title, active tab
- Save/Publish flags; status strings
- `PROPERTIES (n)`, `CONDITIONS (n)`, `.ic-field-tag` count + unique labels
- Editor drafting counts (`OPTION` / `INSERT` / `EXPLANATORY`) in **editor body** only
- Warning badge / error text if open

## Output

Report: active tab, saved vs unpublished, counts, drafting leftovers, warnings, and exactly what changed. No invented metrics. Do not paste customer contract text or brand lists into shared skill repos.
