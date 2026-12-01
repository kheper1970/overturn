# Overturn for Front

**Captures what the AI drafted, what the agent sent, and why, as a replayable case.**

## Install

1. Build: `pnpm --filter @overturn-ai/front-plugin build`
2. Upload `dist/overturn-front-plugin.zip` in Front -> Settings -> Plugins -> Upload
3. Settings: `overturn_api_key`, `agent`, and optionally `decision_fields`, `reason_pack`, `require_reason`

## What it does

- **Draft inserted - N words** once an AI assist, macro or paste lands in the reply box.
- A **reason** picker with the support pack's codes and an optional note.
- On **Send**, sent as drafted is an approve; changed is an edit, with the reason as the case title.
- Overturn failing never blocks the send.

## Source

[`packages/front-plugin`](https://github.com/overturn-ai/overturn/tree/main/packages/front-plugin)
