---
name: custom-domain
description: Connect a custom domain such as trade.example.com to a Hypr Markets terminal and give the person the DNS records to create. Use when the user wants their terminal on their own domain.
---

# Custom domain

1. `get_status` and check that the plan allows custom domains. If it does not, tell the person which plan does
   (`describe_options` has the `planGuide`). You cannot upgrade a plan.
2. Ask the person for the exact hostname. A subdomain such as `trade.example.com` is the usual choice.
3. Call `connect_domain` with `hostname`. The key needs the domains scope; if the call is refused, explain that and ask the person.
4. Give the person the DNS records exactly as returned, and say where to add them (their domain registrar or DNS host).
5. DNS changes can take from minutes to a few hours. Check progress later with `get_status`.

You cannot change anyone's DNS yourself. Never ask for registrar passwords.
