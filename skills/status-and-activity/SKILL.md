---
name: status-and-activity
description: Report on an existing Hypr Markets terminal - claimed or not, live or draft, plan limits, validation, pending approvals and the audit log of who changed what. Use when the user asks for the state of their terminal or what changed recently.
---

# Status and activity

1. `get_status` returns, in one call:
   - claimed or unclaimed
   - live or draft
   - the plan and what it allows
   - the validation result
   - the latest approval requests
2. `get_config` shows the draft next to the published configuration. Compare them to explain what is waiting to go live.
3. `get_activity` is the audit log. Each entry says what changed and who or which key changed it (`via`: api, mcp or approval).
   Filter with `action`, for example `tenant.publish`, and `limit` (1-100).
4. `get_approval` with an `id`, or without one for the latest requests, shows pending, approved, rejected, expired or failed publishes.

Report numbers, wallets and names exactly as the tools return them. Do not guess values the tools did not return.
