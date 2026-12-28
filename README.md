# Global Database MCP Server

**Verified company data for AI agents: company search and verification, KYB and beneficial ownership, financials, people and prospecting, sourced from 400+ official company registries.**

[![MCP Registry](https://img.shields.io/badge/MCP_Registry-com.globaldatabase%2Fmcp-1f6feb)](https://registry.modelcontextprotocol.io/v0/servers?search=com.globaldatabase)
[![mcptry](https://mcptry.com/badge/com.globaldatabase/mcp)](https://mcptry.com/servers/com.globaldatabase/mcp)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
<br>
[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=global-database&config=eyJ0eXBlIjogImh0dHAiLCAidXJsIjogImh0dHBzOi8vbWNwLmdsb2JhbGRhdGFiYXNlLmNvbS9tY3AifQ==)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_server-0098FF?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=global-database&config=%7B%22type%22%3A%20%22http%22%2C%22url%22%3A%20%22https%3A%2F%2Fmcp.globaldatabase.com%2Fmcp%22%7D)
[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=global-database&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.globaldatabase.com%2Fmcp%22%7D)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-global-database-mcp-server-9c21d0e5/badge.svg)](https://www.tensorblock.co/mcp/servers/github-global-database-mcp-server-9c21d0e5)


The [Global Database](https://globaldatabase.com/) MCP server connects Claude, ChatGPT,
Microsoft Copilot, Cursor, VS Code, Gemini and any other [Model Context Protocol](https://modelcontextprotocol.io/)
client to company data that traces back to official government registries. It is a hosted
service: there is nothing to install or run, and you sign in with your Global Database
account (or create a free one) the first time you connect.

| | |
|---|---|
| **Endpoint** | `https://mcp.globaldatabase.com/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 with PKCE and Dynamic Client Registration |
| **Registry name** | `com.globaldatabase/mcp` |

## Contents

- [What you can do](#what-you-can-do)
- [Quick start](#quick-start)
- [Install by client](#install-by-client)
- [Authentication and security](#authentication-and-security)
- [Tools](#tools)
- [Resources and prompts](#resources-and-prompts)
- [Plugins and skills](#plugins-and-skills)
- [Where it is available](#where-it-is-available)
- [Support](#support)
- [About this repository](#about-this-repository)

## What you can do

Ask in plain language; the agent picks the tools.

| Use case | Example prompt |
|---|---|
| Company due diligence | *"Run a due diligence check on Tesco PLC: registry details, officers, shareholders and the last three years of financials."* |
| Company snapshot | *"Give me a quick snapshot of the company behind ocado.com."* |
| KYB / compliance | *"Verify this supplier in the official registry and list its directors and shareholders."* |
| Ownership | *"Show the corporate group structure of this company."* |
| Reverse lookups | *"Which companies list this person as an officer, across jurisdictions?"* |
| Prospecting | *"Build a list of software companies in Germany with 50–200 employees."* |
| People and contacts | *"Find the finance leadership at this company and enrich their contact details."* |

## Quick start

Most clients only need the URL:

```text
https://mcp.globaldatabase.com/mcp
```

Add it as a remote (HTTP) MCP server, connect, and complete the browser sign-in. The
client discovers the tools from the server; nothing else goes in the config.

## Install by client

Configuration keys differ between clients (`mcpServers` vs `servers`, `url` vs `httpUrl` vs
`serverUrl`). A config copied into the wrong client usually loads without an error and
connects to nothing, so use the block for your client.

<details>
<summary><strong>Claude (claude.ai, Claude Desktop)</strong></summary>

Open [Global Database in the Claude directory](https://claude.ai/directory/global-database)
and add it, or go to **Settings → Connectors → Add custom connector** and enter
`https://mcp.globaldatabase.com/mcp`.

</details>

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude mcp add --transport http global-database https://mcp.globaldatabase.com/mcp
```

Or install the plugin, which adds the server and three skills
(see [Plugins and skills](#plugins-and-skills)):

```text
/plugin marketplace add global-database/mcp-server
/plugin install global-database@global-database
```

</details>

<details>
<summary><strong>ChatGPT</strong></summary>

Open the [Global Database app](https://chatgpt.com/plugins/plugin_asdk_app_696f807d21a481918a1ed1f43d719ce9)
in the ChatGPT app directory and connect it.

</details>

<details>
<summary><strong>Cursor</strong></summary>

Use the **Add to Cursor** button above, or add this to `~/.cursor/mcp.json` (global) or
`.cursor/mcp.json` (per project):

```json
{
  "mcpServers": {
    "global-database": {
      "type": "http",
      "url": "https://mcp.globaldatabase.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><strong>VS Code (GitHub Copilot)</strong></summary>

Use the **Install in VS Code** button above, or run:

```bash
code --add-mcp '{"name":"global-database","type":"http","url":"https://mcp.globaldatabase.com/mcp"}'
```

To share it with a repository, commit `.vscode/mcp.json` (this repo contains exactly that
file). Note the top-level key is **`servers`**, not `mcpServers`:

```json
{
  "servers": {
    "global-database": {
      "type": "http",
      "url": "https://mcp.globaldatabase.com/mcp"
    }
  }
}
```

For a user-level setup, run **MCP: Open User Configuration** from the Command Palette.
(`~/.copilot/mcp-config.json` belongs to the separate GitHub Copilot CLI, which expects
`mcpServers`.)

</details>

<details>
<summary><strong>Microsoft Copilot Studio</strong></summary>

Available as a certified connector:
[Global Database for Copilot Studio](https://marketplace.microsoft.com/en-us/product/WA200012567).

To add it manually: in your agent go to **Tools → Add a tool → Model Context Protocol → New
MCP server**, enter `https://mcp.globaldatabase.com/mcp` and choose **OAuth 2.0** with
dynamic discovery. Leave **Scope** empty; the server publishes no scopes and a non-empty
value makes the token request fail.

Copilot Studio does not pass the server's MCP `instructions` to the agent. After connecting,
paste [`copilot-studio-instructions.md`](copilot-studio-instructions.md) into **Agent →
Overview → Instructions**.

</details>

<details>
<summary><strong>Kiro</strong></summary>

Use the **Add to Kiro** button above, or add this to `.kiro/settings/mcp.json` (workspace) or
`~/.kiro/settings/mcp.json` (user):

```json
{
  "mcpServers": {
    "global-database": {
      "url": "https://mcp.globaldatabase.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

Install the extension from this repository (adds the server and the three skills):

```bash
gemini extensions install https://github.com/global-database/mcp-server
```

Or add the server to `settings.json`:

```json
{
  "mcpServers": {
    "global-database": {
      "httpUrl": "https://mcp.globaldatabase.com/mcp",
      "authProviderType": "dynamic_discovery"
    }
  }
}
```

</details>

<details>
<summary><strong>Gemini Enterprise</strong></summary>

Admins can add Global Database to their Gemini Enterprise app as a ready-made **A2A agent**
(Standard and Plus) or as an **MCP connector** (all editions). Each user signs in with their
own Global Database account. Step-by-step guide and the agent card to paste:
[`gemini-enterprise/`](gemini-enterprise/README.md).

</details>

<details>
<summary><strong>Google Antigravity</strong></summary>

This repository is an Antigravity plugin (the MCP server plus three skills). Clone it and
install it:

```bash
git clone https://github.com/global-database/mcp-server
agy plugin install ./mcp-server
```

Or add only the server to your MCP configuration (Antigravity uses `serverUrl`):

```json
{
  "mcpServers": {
    "global-database": {
      "serverUrl": "https://mcp.globaldatabase.com/mcp"
    }
  }
}
```

</details>

<details>
<summary><strong>Perplexity</strong></summary>

Custom connectors require a Pro or Enterprise plan. In **Settings → Connectors → Custom
connector → Remote**, enter:

| Field | Value |
|---|---|
| Name | Global Database |
| MCP Server URL | `https://mcp.globaldatabase.com/mcp` |
| Authentication | OAuth |
| Transport | Streamable HTTP |

Then open the connector card to sign in.

</details>

<details>
<summary><strong>Grok</strong></summary>

At [grok.com/connectors](https://grok.com/connectors), choose **New Connector → Custom**,
enter `https://mcp.globaldatabase.com/mcp` and complete the sign-in.

</details>

<details>
<summary><strong>Zapier and n8n</strong></summary>

- **Zapier:** use the [Global Database app](https://zapier.com/apps/global-database/integrations),
  or add `https://mcp.globaldatabase.com/mcp` as a custom MCP connection.
- **n8n:** install the community node
  [`n8n-nodes-globaldatabase`](https://www.npmjs.com/package/n8n-nodes-globaldatabase)
  from **Settings → Community Nodes**.

</details>

<details>
<summary><strong>Other MCP clients</strong></summary>

Any client that supports remote MCP servers with OAuth works: add
`https://mcp.globaldatabase.com/mcp` as a Streamable HTTP server and sign in when prompted.

</details>

## Authentication and security

- **OAuth 2.1 with PKCE and Dynamic Client Registration.** The client registers itself;
  there are no client IDs or secrets to configure.
- **Account sign-in, no API keys.** On first connect a browser window opens a Global
  Database sign-in page. Sign in with your account or choose **Create a free account**.
- **Explicit consent.** A consent screen shows which account is being connected and which
  client is asking, with **Authorize** and **Deny**.
- **Credentials stay server-side.** The API key is fetched server-to-server after sign-in,
  held in the access-token claims and never passed as a tool argument or shown to the model.

To report a vulnerability, see [`SECURITY.md`](SECURITY.md).
[Privacy policy](https://mcp.globaldatabase.com/static/privacy.html) ·
[Terms](https://mcp.globaldatabase.com/static/terms.html)

## Tools

Tool calls run against your Global Database account.

**Company lookup**

| Tool | Description |
|---|---|
| `get_company_by_website` | Look up a company by website URL or domain. |
| `get_company_by_linkedin` | Look up a company by LinkedIn URL or public ID. |
| `get_company_by_identifiers` | Look up a company by name, registration number, VAT, ticker, website, email or LinkedIn. |
| `get_company_details` | Full company profile by `company_id`. |
| `get_digital_insights` | Web traffic, rankings, traffic sources, WHOIS and technologies. |

**Financials and ownership**

| Tool | Description |
|---|---|
| `get_company_financials` | Balance sheet, ratios and key metrics per year. |
| `get_company_ownership` | Shareholders and corporate group structure. |

**KYB: official registry data**

| Tool | Description |
|---|---|
| `kyb_search` | Search official government registries for KYB and compliance checks. |
| `kyb_company_details` | Official registry details for a company. |
| `kyb_officers` | Directors, secretaries and other officers. |
| `kyb_shareholders` | Shareholders from the official registry. |
| `kyb_group_structure` | Corporate group structure from the official registry. |
| `kyb_financial` | Detailed financial statements across multiple years. |
| `kyb_officers_search` | Reverse officer lookup by a person's name, across jurisdictions. |
| `kyb_shareholders_search` | Reverse shareholder lookup by holder name, across jurisdictions. |
| `kyb_ubo` | Ultimate beneficial owners: the natural persons who ultimately own or control a company, traced through every corporate layer. Can start an external ownership report, which uses credits. |
| `kyb_ubo_job_status` | Follow a UBO job started by `kyb_ubo`. Free. |

**People and contacts**

| Tool | Description |
|---|---|
| `search_employees` | Find people at a company, or people by name, role, department or seniority. |
| `get_employee_details` | Full profile for one person from a `search_employees` result. |
| `find_people_by_domain` | Find people at companies given by web domain. |
| `enrich_employee_contacts` | Find and enrich one named contact: email, phone, social profiles. |

**Prospecting**

| Tool | Description |
|---|---|
| `prospecting` | Search and filter companies by country, industry, size, revenue and more. |
| `get_nomenclature` | Lookup values for the prospecting filters. |

**Account**

| Tool | Description |
|---|---|
| `check_api_key` | Verify the connection and return the current account. |

## Resources and prompts

The server exposes reference data as MCP resources, so a client can load it once per
conversation instead of spending a tool call on it:

| Resource | Contents |
|---|---|
| `gdb://nomenclature/country` | Countries for the `prospecting` location filter. |
| `gdb://nomenclature/kyb-countries` | Countries for `kyb_search`. |
| `gdb://nomenclature/company-status` | Company status values for `prospecting`. |
| `gdb://nomenclature/department` | Department IDs for `search_employees`. |
| `gdb://nomenclature/seniority` | Seniority IDs for `search_employees`. |
| `gdb://docs/prospecting-filters` | Prospecting filter catalog: field names and value formats. |
| `gdb://docs/intent-glossary` | Keyword-to-tool glossary for routing a request. |

Larger hierarchical nomenclatures (NACE, ISIC, SIC, industry focus, region) are served by
the `get_nomenclature` tool and its `search` parameter.

Prompts: `company_research`, `due_diligence`, `lead_generation`, `competitor_analysis`,
`market_research`.

## Plugins and skills

The server is also packaged as a plugin with three skills:

| Skill | What it does |
|---|---|
| `company-due-diligence` | Structured KYB review: resolve the entity, then combine registry details, officers, shareholders, group structure and financials into one dossier. |
| `company-snapshot` | One-screen company profile. |
| `prospect-list` | Target account list from firmographic filters, optionally enriched with contacts. |

| Package | Location |
|---|---|
| Claude Code plugin | [`plugins/global-database`](plugins/global-database), marketplace in [`.claude-plugin/`](.claude-plugin/) |
| Cursor plugin | [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json) |
| Codex plugin | [`codex/`](codex/) |
| Gemini CLI extension | [`gemini-extension.json`](gemini-extension.json) |
| Antigravity plugin | [`plugin.json`](plugin.json), [`mcp_config.json`](mcp_config.json) |

## Where it is available

| Directory | Listing |
|---|---|
| Official MCP Registry | [`com.globaldatabase/mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=com.globaldatabase) |
| Claude connectors directory | [Global Database](https://claude.ai/directory/global-database) |
| ChatGPT app directory | [Global Database](https://chatgpt.com/plugins/plugin_asdk_app_696f807d21a481918a1ed1f43d719ce9) |
| Microsoft Marketplace | [Global Database for Copilot Studio](https://marketplace.microsoft.com/en-us/product/WA200012567) (certified connector) |
| Zapier | [Global Database](https://zapier.com/apps/global-database/integrations) |
| Cursor Directory | [Global Database](https://cursor.directory/plugins/mcp-global-database-3) |
| Smithery | [global-database](https://smithery.ai/servers/global-database) |
| Glama | [com.globaldatabase/mcp](https://glama.ai/mcp/connectors/com.globaldatabase/mcp) |
| LobeHub | [global-database-mcp-server](https://lobehub.com/mcp/global-database-mcp-server) |
| mcptry | [com.globaldatabase/mcp](https://mcptry.com/servers/com.globaldatabase/mcp) |

The full list, including pending submissions, is maintained in [`PUBLISHING.md`](PUBLISHING.md).

## Support

- Product and account questions: [globaldatabase.com/contact-us](https://globaldatabase.com/contact-us)
- Partnerships and directory listings: [office@globaldatabase.com](mailto:office@globaldatabase.com)
- Security reports: [`SECURITY.md`](SECURITY.md)

## About this repository

This repository holds the public distribution files for the hosted server: the registry
manifest (`server.json`), client configs (`.mcp.json`, `mcp.json`, `.vscode/mcp.json`),
plugin packages for Claude Code, Cursor, Codex and Gemini CLI, the skills, and the Copilot
Studio instructions. The server implementation and the Global Database API are not open
source.

Maintainers: publishing, registry authentication and directory status are documented in
[`PUBLISHING.md`](PUBLISHING.md).

## License

The contents of this repository are released under the [MIT License](LICENSE).
