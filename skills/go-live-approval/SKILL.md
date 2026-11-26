---
name: go-live-approval
description: Take a Hypr Markets terminal from draft to live - final checks, the person's claim, the publish approval link and tracking the result. Use when the user says the terminal is ready, wants to launch or publish, or asks why it is not live yet.
---

# Go live

Publishing always needs the person. You prepare everything and hand them two links.

## Steps

1. `validate`. Fix errors and tell the person about every warning. A `PLAN_FEATURES_HIDDEN` warning means a setting needs a
   higher plan and will not take effect when published. Offer to remove it; you cannot upgrade the plan.
2. Walk through the launch checklist (MCP resource `hypr://docs/launch-checklist`): brand, logo, markets, builder wallet,
   fee, compliance section (operator name, support email, blocked countries, terms and privacy links).
3. `get_status`. If the terminal is not claimed yet, give the person the `claimUrl` from `create_broker` and wait.
   They sign in with their wallet and sign the operator agreement.
4. After the claim, call `request_publish` (optionally with a short `note`) and give the person the `approvalUrl`.
   They review brand, builder wallet and fee, then approve.
5. Check the outcome with `get_approval`.

If you change the draft after `request_publish`, that request becomes void. Ask for a new one.
