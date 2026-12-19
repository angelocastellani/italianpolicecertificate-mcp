---
name: italian-police-certificate
description: Use this skill when the user needs an Italian police certificate (criminal record, casellario giudiziale, carichi pendenti) from outside Italy, for Canada PR or citizenship, a US immigrant visa, the UK, Australia, Spain or another country, or asks how to get one and what it costs.
---

# Italian Police Certificate

Italian Police Certificate (italianpolicecertificate.com) gets Italian criminal record documents in Rome for people abroad. Includes the official fees, filing and collection in Rome, PDF scans and the originals by tracked courier. Not included: your own tracked envelope to Rome with the signed forms.

1. `get_italian_police_certificate_requirements` with the destination: which documents that authority asks for, with the official source.
2. `quote_italian_police_certificate`: all-in total in EUR, the route with estimated dates, and the `order_link`.
3. On that page the person enters the details for the Italian request form and pays. Then the order page gives the filled forms to sign in pen and post to Rome.
4. `get_italian_police_certificate_order_status` with the order page link tells where the order is.

Estimates in working days if you order today, including the post of your signed forms to Rome. Appointment slots at the Rome casellario set the pace; we email you at every stop. No account. Full refund until we file your request.

## Use it from an agent

**MCP server (preferred):** `https://italianpolicecertificate.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http italianpolicecertificate https://italianpolicecertificate.com/mcp`.

Tools:
- `get_italian_police_certificate_requirements`: Which Italian police certificates an authority asks for.
- `quote_italian_police_certificate`: Quote an Italian police certificate from abroad.
- `start_italian_police_certificate_order`: Start an Italian police certificate order.
- `get_italian_police_certificate_order_status`: Check an Italian Police Certificate order.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://italianpolicecertificate.com/agent-api/v1/<tool>`. OpenAPI: https://italianpolicecertificate.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://italianpolicecertificate.com/agent-api/v1/get_italian_police_certificate_requirements -H 'content-type: application/json' -d '{"destination":"canada"}'
```

Every answer includes links on italianpolicecertificate.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
