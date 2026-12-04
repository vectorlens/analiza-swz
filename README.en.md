# Analiza SWZ · Polish tender document analysis

[Polski](README.md)

Check the bid deadline, bid security requirements and contract amendments for a public tender on Poland’s **e-Zamówienia** platform. Give Claude the procedure link and ask what changed. Follow the citations back to the original pages. The connector uses the free VECTORLENS service. No VECTORLENS account is required.

**[Connect Analiza SWZ to Claude (setup in Polish)](https://przetargi.vectorlens.ai/)**

[Watch the 36-second demo](https://przetargi.vectorlens.ai/#film) · [Ask your first question (in Polish)](https://przetargi.vectorlens.ai/#pytanie)

## A public tender example

For the [university library renovation in Toruń](https://ezamowienia.gov.pl/mp-client/search/list/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5), ask Claude whether the buyer extended the bid deadline and which page of each amendment confirms the change.

The deadline moved from 28 October 2026 to 5 November, then to **19 November at 11:00 local time**. [Original specification](https://ezamowienia.gov.pl/mp-readmodels/api/Tender/DownloadDocument/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5_13#page=10) · [Amendment 3](https://ezamowienia.gov.pl/mp-readmodels/api/Tender/DownloadDocument/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5_32#page=1) · [Amendment 4](https://ezamowienia.gov.pl/mp-readmodels/api/Tender/DownloadDocument/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5/ocds-148610-f9fff13e-204d-4b35-a053-311fdcd496e5_47#page=1)

<details>
<summary>Manual setup, Claude Code and ChatGPT Desktop</summary>

Configure a remote HTTP MCP server named **Analiza SWZ** with the URL `https://przetargi.vectorlens.ai/mcp`. Claude has prefilled forms for [personal accounts](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Analiza+SWZ&connectorUrl=https%3A%2F%2Fprzetargi.vectorlens.ai%2Fmcp) and [Team workspace owners](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=Analiza+SWZ&connectorUrl=https%3A%2F%2Fprzetargi.vectorlens.ai%2Fmcp). After the owner adds the connector, members select **Analiza SWZ → Connect** in [their connector settings](https://claude.ai/customize/connectors).

- **Claude Code** — in a session, run `/plugin marketplace add vectorlens/analiza-swz`, then `/plugin install analiza-swz@vectorlens-przetargi`. Confirm the installation and start a new session.
- **ChatGPT Desktop, local Work/Codex mode** — in a terminal, run `codex plugin marketplace add https://github.com/vectorlens/analiza-swz.git`, then `codex plugin add analiza-swz@vectorlens-przetargi`. Select the plugin in a new local conversation.

</details>

Version 1.x keeps the plugin name `analiza-swz`, the marketplace name `vectorlens-przetargi` and the HTTP MCP URL above. The connector configuration and instructions in this repository are MIT licensed. [License](LICENSE) · [Terms](https://przetargi.vectorlens.ai/terms) · [Privacy](https://przetargi.vectorlens.ai/privacy#english) · [Support](mailto:hello@vectorlens.ai) · [Report an issue](https://github.com/vectorlens/analiza-swz/issues)
