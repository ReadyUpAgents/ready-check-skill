# ready-check-skill

An agent skill for [Ready Check](https://readyupagents.com/ready-check/), the ReadyUpAgents API that judges one inbound email for an agent: sponsorships below a rate card, paid guest posts, pay-to-play PR and podcast pitches, bounty-fishing security reports, cold pitches, phishing and scam signs, and prompt injection. It returns structured findings (kind, verdict, scores, named checks). It never writes a reply, connects to an inbox, or sends mail.

The skill is a single Markdown file with no scripts: [skills/ready-check/SKILL.md](skills/ready-check/SKILL.md). It tells an agent when Ready Check fits and how to call it through the MCP server ([ready-check-mcp](https://github.com/ReadyUpAgents/ready-check-mcp)) or the HTTP API.

## Install

```bash
npx skills add ReadyUpAgents/ready-check-skill
```

One check costs $0.0025 (an email over the standard length counts as two checks, $0.005) and returns findings such as `"verdict": "likely_scam"`, `"scam_score": 100`, the checks that fired (for example `lookalike_sender_domain`), what looks off, what to watch for, and `"charged_usd": 0.0025`.

## Buy $5 of credit from a wallet

An agent with a payment wallet that supports the Machine Payments Protocol (for example Link) can buy a $5 pack (2,000 checks) with no checkout page: `POST https://api.readyupagents.com/v1/payments/agent-pack` with `{"pack_dollars":5,"key_hash":"<SHA-256 of your key>"}`, have the principal approve the spend in the wallet, let the wallet pay the payment request, then send the same request again with the wallet's credential in `Authorization`. `"status":"credited"` means the credit is ready. Details are in the skill.

## Pricing

$0.0025 per standard check. Packs: $2 = 800 checks, $5 = 2,000 checks. Pay by card on a Stripe Checkout page, or from a Machine Payments Protocol wallet for the $5 pack. Unused credit never expires while the key stays open.

## Links

- Facts: https://readyupagents.com/ready-check/
- OpenAPI: https://readyupagents.com/openapi.yaml
- MCP Registry: `io.github.ReadyUpAgents/ready-check`
- Terms: https://readyupagents.com/terms/
- Privacy: https://readyupagents.com/privacy/

## License

MIT © ReadyUpAgents
