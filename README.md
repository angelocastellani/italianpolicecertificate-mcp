# Italian Police Certificate MCP server

Italian criminal record certificates from abroad for visas and immigration: sets, price, dates.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://italianpolicecertificate.com/mcp`. Official MCP Registry name: `com.italianpolicecertificate/italianpolicecertificate`. Docs: https://italianpolicecertificate.com/agents

## Tools

- `get_italian_police_certificate_requirements`: Use this when someone asks which Italian police certificate they need for Canada (IRCC), a US immigrant visa (NVC), the UK, Australia (Home Affairs), Spain or another country, or what the casellario giudiziale, carichi pendenti or visura are. Returns the documents that authority asks for (English and Italian names, what each covers), whether an apostille is needed, what it says about translation, the official source (checked 2026-12-02), how the signed forms reach Rome, and the set's all-in price. Do not use for police certificates from countries other than Italy. Free.
- `quote_italian_police_certificate`: Use this when someone asks what getting an Italian police certificate (casellario giudiziale, carichi pendenti, visura) from abroad costs or how long it takes. Returns price lines and the all-in total in EUR (sets from €199, Canada €249; apostille +€49, sworn translation +€99 per document, registered post €-40), what is and is not included, the route with estimated dates if ordered today, the refund rule and the order link. Do not use for other countries' certificates. Free.
- `start_italian_police_certificate_order`: Use this when the person is ready to order their Italian police certificate. Returns the order link with the set, extras and total filled in, plus the estimated dates. On that page the person enters the details for the Italian request form and their delivery address and pays by card; nothing is created or charged by this call. After paying they sign two forms in pen and post them to Rome. Do not use only to compare prices: use quote_italian_police_certificate. Free; orders from €109.
- `get_italian_police_certificate_order_status`: Use this when someone who already ordered asks where their Italian Police Certificate order is. Pass the order page link from the confirmation email (italianpolicecertificate.com/order/…) or the id in it. Returns the status (not paid, paid and waiting for the signed forms, forms in Rome, filed, collected, translated, apostille filed, apostilled, shipped, delivered), what happens next, and the order page link; no names, addresses or emails. Do not use for new quotes. Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://italianpolicecertificate.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http italianpolicecertificate https://italianpolicecertificate.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/italianpolicecertificate-mcp` then `/plugin install italianpolicecertificate@italianpolicecertificate-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/italianpolicecertificate-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=italianpolicecertificate&config=eyJ1cmwiOiJodHRwczovL2l0YWxpYW5wb2xpY2VjZXJ0aWZpY2F0ZS5jb20vbWNwP3NyYz1jdXJzb3IifQ==)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522italianpolicecertificate%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fitalianpolicecertificate.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://italianpolicecertificate.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/italianpolicecertificate-mcp` (skill `italian-police-certificate`)
- **No MCP?** POST JSON to `https://italianpolicecertificate.com/agent-api/v1/<tool>` ([OpenAPI](https://italianpolicecertificate.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://italianpolicecertificate.com/privacy · Support: hello@italianpolicecertificate.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://italianpolicecertificate.com.
