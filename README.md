# AloZen Extension for Google Gemini CLI

Connect **Google Gemini CLI** directly to your **AloZen** digital office employee. Delegate operational office tasks and check live task progress right from your terminal — authenticated securely via **OAuth 2.1 + PKCE** (`https://dashboard.alozen.de/mcp`) with strict tenant isolation.

## Prerequisites
- An active [AloZen](https://alozen.de/) business account (14-day free trial available without a credit card)
- [Google Gemini CLI](https://geminicli.com) installed (`npm install -g @google/gemini-cli`)

## 1-Command Installation

```bash
gemini extensions install https://github.com/alozen1/alozen-gemini-extension
```

*(Alternatively, install locally from this folder: `gemini extensions install /path/to/gemini-extension`)*

## Authenticate with AloZen

Start Gemini CLI and run:

```text
/mcp auth alozen
```

Your browser opens the AloZen OAuth 2.1 consent screen (`https://dashboard.alozen.de/oauth/consent`). Sign in with your authorized AloZen account and approve access.

## Exposed MCP Tools

| Tool | Mode | Description |
|---|---|---|
| `auftrag_geben` | Write / Action | Delegates a task to your AloZen digital office employee within your business's rules and approval gates. Returns a UUID `auftrag_id`. |
| `auftrag_ansehen` | Read-only | Reads live status, result, and open questions for an existing `auftrag_id`. |

## Example Prompts
- *"Beauftrage meinen AloZen-Mitarbeiter, den Status aller offenen Kundenanliegen von heute zusammenzufassen."*
- *"Prüfe den aktuellen Stand meines AloZen-Auftrags `<auftrag_id>`."*

## Security & Privacy
- **OAuth 2.1 + PKCE (S256)** with Dynamic Client Registration (RFC 7591) and Protected Resource Metadata (RFC 9728).
- **Strict Tenant Isolation:** OAuth tokens are issued with a dedicated least-privilege scope restricted exclusively to `https://dashboard.alozen.de/mcp` with zero direct database access.
- **Same Rules & Approvals:** Every task delegated from Gemini runs through the exact same AloZen business rules, permissions, and approval gates as WhatsApp and the AloZen Dashboard.

## Links
- Website: https://alozen.de/
- Help & Documentation: https://alozen.de/hilfe/
- Privacy Policy: https://alozen.de/datenschutz/
- Terms of Service: https://alozen.de/agb/
- Imprint: https://alozen.de/impressum/
- Support: https://alozen.de/kontakt/ (E-Mail: support@alozen.de)

## License
MIT License — see [LICENSE](./LICENSE).
