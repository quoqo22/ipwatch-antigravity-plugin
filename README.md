<p><img src="assets/logo.svg" alt="IPWatch" width="64" height="64"></p>

# IPWatch Plugin for Google Antigravity

Connect Google Antigravity to your [IPWatch](https://ipwatch.in) account to monitor Indian Trade Marks Journals, inspect watch matches, run similarity searches, check brand-protection findings, and generate trademarkability clearance assessment reports.

## Prerequisites

- An active [IPWatch](https://ipwatch.in) account.
- AI assistant access enabled for your IPWatch account (an account owner can turn it on under **Account** settings or directly during the OAuth consent prompt).

## Installation

### Antigravity App / IDE

Once published in the Antigravity Marketplace, open **Customizations → Marketplace**, search for **IPWatch**, and click **Add**.

### Antigravity CLI

Install from the repository or a local clone:

```bash
agy plugin install https://github.com/quoqo22/ipwatch-antigravity-plugin
```

### Gemini CLI

```bash
gemini extensions install https://github.com/quoqo22/ipwatch-antigravity-plugin
```

## Authentication

IPWatch connects over Streamable HTTP (`https://ipwatch.in/mcp`) using **OAuth 2.0 with PKCE** and Dynamic Client Registration — no manual API key is required.

1. Open **Customizations → Installed → MCP Servers** in Antigravity.
2. Click **Authenticate** next to `ipwatch_ipwatch`.
3. Sign in to your IPWatch account in the browser, choose the account you want to connect, and click **Allow**.

Access is scoped to the single account you approve and can be revoked at any time from your IPWatch account settings.

## Available Tools

| Tool | Description |
| --- | --- |
| `list_watched_marks` | List marks currently watched in your IPWatch account. |
| `list_matches` | List Trade Marks Journal matches found for your watched marks. |
| `get_match` | Inspect full details and journal metadata for a specific watch match. |
| `search_mark` | Search Indian trademarks similar to a word mark across specified classes (shows opposition deadlines when open). |
| `list_searches` | List past trademark searches saved in your account. |
| `get_search` | Retrieve results for a saved trademark search. |
| `brand_protection_status` | Check brand-protection monitoring status for your protected marks. |
| `list_brand_findings` | List lookalike domain, marketplace, and social findings for your protected brands. |
| `get_brand_finding` | Inspect evidence and details for a specific brand-protection finding. |
| `generate_clearance_report` | Generate a trademarkability / clearance assessment report. |
| `list_clearance_reports` | List saved clearance assessment reports with verdicts and PDF links. |
| `get_clearance_report` | Retrieve a saved clearance assessment report by ID, including citations and analysis. |

## Example Prompts

- *"List my watched marks and show any new trademark journal matches needing review"*
- *"Search Indian trademarks for a proposed brand name and summarize conflicts"*
- *"Check my brand protection status and list recent clearance reports"*

## Support & Legal

- **Website:** https://ipwatch.in
- **Support:** support@quoqotech.zohodesk.in
- **Privacy Policy:** https://ipwatch.in/privacy
- **Terms of Use:** https://ipwatch.in/terms
