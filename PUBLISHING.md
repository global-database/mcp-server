# Publishing and listing

Where this server is (or can be) listed, and what each channel needs from this repo.

Most directories — Glama, PulseMCP, mcp.so, awesome-mcp-servers clones, and a growing set
of clients — either scrape the [official MCP Registry](https://registry.modelcontextprotocol.io)
or scrape GitHub. Getting the registry entry right and keeping the repo metadata clean
covers the majority of them; the rest are per-channel forms.

## 1. Official MCP Registry (highest leverage)

Manifest: [`server.json`](server.json) — schema `2025-12-11`, remote `streamable-http`.

The `com.globaldatabase/mcp` name is a reverse-DNS namespace, so publishing needs **DNS
authentication** on `globaldatabase.com` (the alternative, `io.github.global-database/mcp`,
uses GitHub OAuth instead and needs no DNS record, but reads as a personal namespace).

### One-time: DNS key

```bash
MY_DOMAIN="globaldatabase.com"

# macOS: system openssl is LibreSSL and cannot do Ed25519 — use openssl@3
# (brew install openssl@3; /opt/homebrew/opt/openssl@3/bin/openssl)
openssl genpkey -algorithm Ed25519 -out key.pem

PUBLIC_KEY="$(openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64)"
echo "${MY_DOMAIN}. IN TXT \"v=MCPv1; k=ed25519; p=${PUBLIC_KEY}\""
```

Add that TXT record on the **apex** of `globaldatabase.com` — not under a `_mcp-auth`
selector, which the registry does not read. Keep `key.pem` out of this repo.

### Publish

```bash
brew install mcp-publisher   # or the release tarball

# 32-byte Ed25519 seed as hex (the -text/grep variant can pick up the "pub:" line)
PRIVATE_KEY="$(openssl pkey -in key.pem -outform DER | tail -c 32 | xxd -p -c 64 | tr -d '\n')"
mcp-publisher login dns --domain globaldatabase.com --private-key "${PRIVATE_KEY}"
mcp-publisher publish
```

CI does the same on a version tag — [`.github/workflows/publish-mcp.yml`](.github/workflows/publish-mcp.yml).
It expects the private key in the `MCP_PRIVATE_KEY` secret of a protected
`mcp-registry-publish` environment. Set it with the same hex encoding:
`openssl pkey -in key.pem -outform DER | tail -c 32 | xxd -p -c 64 | tr -d '\n' | gh secret set MCP_PRIVATE_KEY --repo global-database/mcp-server --env mcp-registry-publish`.
v0.2.1 was published this way on 2026-12-03 (tag `v0.2.1`). Each publish needs a new `version`; the workflow takes
it from the tag.

Verify:

```bash
curl -s "https://registry.modelcontextprotocol.io/v0.1/servers/com.globaldatabase%2Fmcp/versions/latest" | jq
```

## 2. GitHub repo metadata

Directories that scrape GitHub rank on description, topics, licence and README. Set them
once:

```bash
gh repo edit global-database/mcp-server \
  --description "Remote MCP server for Global Database — company profiles, financials, ownership, people search, prospecting and KYB/compliance lookups." \
  --homepage "https://mcp.globaldatabase.com" \
  --add-topic mcp --add-topic mcp-server --add-topic model-context-protocol \
  --add-topic claude --add-topic company-data --add-topic kyb \
  --add-topic prospecting --add-topic enrichment --add-topic b2b-data
```

`LICENSE` (MIT, metadata only) is already in the repo — GitHub's licence detection and
several directory filters depend on it.

## 3. Per-client packaging already in this repo

| Channel | File | Notes |
|---|---|---|
| Claude Code plugin marketplace | `.claude-plugin/marketplace.json`, `plugins/global-database/` (the plugin itself) | `/plugin marketplace add global-database/mcp-server` |
| Cursor plugin marketplace | `.cursor-plugin/plugin.json`, `mcp.json` | Publisher application sent again 2026-12-03 (the earlier one left no listing: `cursor.com/marketplace/global-database` was 404). Cursor reviews every plugin by hand. |
| Gemini CLI extension | `gemini-extension.json` | `gemini extensions install <repo url>`. Gallery ([geminicli.com/extensions](https://geminicli.com/extensions/)) crawls public repos with the `gemini-cli-extension` topic daily; topic added 2026-11-30; **listed** since 2026-12-04 (v0.2.1, MCP). |
| Generic MCP config | `.mcp.json`, `mcp.json` | Read by Claude Code, Cursor and most clients. |
| Smithery | `smithery.yaml` (server repo) | Listed as `global-database`. |
| Microsoft Copilot Studio | `copilot-studio-instructions.md` | Connector setup lives in the server repo. |

## 4. Directories — state as of 2026-09-01

Each row below was checked against the live site on that date, not inferred.

**Done, nothing to submit:**

| Directory | Note |
|---|---|
| [Smithery](https://smithery.ai/servers/global-database) | Listed. |
| [Glama](https://glama.ai/mcp/connectors/com.globaldatabase/mcp) | Listed, and it does ingest the official registry — the entry carries our `server.json` description verbatim. **Listed twice**: a second entry sits at `com.globaldatabase.mcp/global-database` from an older manual submission. Claim the registry-derived one (GitHub, HTTP challenge, or DNS — we already hold the DNS key) and ask support@glama.ai to drop the other. Claiming the duplicate instead is the wrong way round: the registry-derived entry regenerates no matter how often it is deleted. |
| [Claude Connectors Directory](https://claude.ai/directory/global-database) | Listed at **Community** tier from the pre-portal form, owned by a different organisation than the portal one; it advertises 5 tools against the 23 registered. **2026-10-06:** a full re-submission sits as a draft in the developer portal (<https://claude.ai/directory/manage>, org *ghider666@gmail.com's Organization*, Claude Max), refused at Submit with "A submission with this slug already exists". Do **not** pick another slug — that would list a second connector. Emailed `mcp-review@anthropic.com` 2026-10-06 to move the old listing into the portal org or release the slug — ticket **#142139741**; resubmit after. Test instructions use the self-serve free account ("Create a free account" on the OAuth screen). **2026-12-22: submitted from the portal org as "Global Database Company Intelligence", slug `globaldatabase`** (decision: "Global Database" / `global-database` are still held by the old listing; the submission asks Anthropic to retire or merge it). First automated decision refused it for two policy points, both fixed the same day: the server instructions barred other tools ("never browse the web, never cite sources outside Global Database") — reworded in `system.md` and deployed; and the listing did not state where business contact data comes from, the legal basis and how a listed person opts out — added to the description (public sources, third-party providers and telephone research; legitimate interest, UK/EU GDPR Art. 6(1)(f); removal via privacy@globaldatabase.com with suppression). **Re-submitted 2026-12-22, In review.** The second automated decision (2026-12-22) kept one point: the name or author is too close to another listing, which is our own pre-portal "Global Database" listing. **Appeal CASE-C4425CFE sent 2026-12-23** (brand, domain and server are ours; domain proven in CASE-EE72A0DE; asks Anthropic to approve and retire or merge the old listing). The listing is left unedited while the appeal is open. |
| [OpenAI ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_696f807d21a481918a1ed1f43d719ce9) | Listed since 2026-06-23. |
| [Cursor Directory](https://cursor.directory/plugins/mcp-global-database-3) | Listed. **Also twice** — `plugins/global-database-1` is the duplicate. |
| [mcptop.com](https://mcptop.com/server/openai-global-database) | Third-party leaderboard; ingests automatically, no submission exists. |
| [Claude Plugin Directory](https://claude.com/plugins) | **Re-submitted 2026-10-06 through the developer portal** (<https://claude.ai/directory/manage>, same org as the connector draft), plugin path `plugins/global-database`, tracking `main` — new commits there are scanned and published without resubmitting. Validation passed; held for policy review on three name/brand findings that come from the old connector listing being owned elsewhere, and should clear once that listing is moved and the two are paired. The earlier 2026-09-01 submission through the Claude Console form is superseded — withdraw it there if it still shows. The listing icon is `.claude-plugin/icon.png`, fixed at first save and not changeable afterwards. **2026-12-14: "Needs changes"** — the automatic check re-ran on `main` at `0df8d2e` (a docs-only merge) and refused v0.2.1 on three name findings, all matching our own assets: the connector `global-database` (the old listing), the plugin `global-database/mcp-server`, and the GitHub owner `global-database`. **Appeal CASE-844BE048 sent the same day** ("I have permission or a license", with proof and the open tickets). **Any push to `main` closes the appeal** (every commit there is a new plugin version), so merge nothing into `main` until Anthropic decides. Optional, after the decision: rename `plugins/global-database/mcp.json` to `.mcp.json` (portal note). |

**Open:**

| Directory | State |
|---|---|
| [PulseMCP](https://www.pulsemcp.com/submit) | **Cannot submit.** The form is closed: "we are not accepting new MCP server or client submissions, and we are not making changes to existing listings", and it points at the Official MCP Registry as the thing to do instead — which is done. They say they will pick it up when their pipeline reopens. The banner still reads "until mid-August" well past that date, so treat the restart as unscheduled. |
| [mcp.so](https://mcp.so/submit?type=remote-server) | **Paid — $39** for a remote-server listing. A spend decision, not a packaging task. |
| VS Code / GitHub MCP gallery ([github.com/mcp](https://github.com/mcp)) | Not an automatic ingest of the official registry: `api.mcp.github.com` is a separate, curated service. **The route in does exist** (this row used to say it had not been found): publish to the official registry, then request onboarding in [github/github-mcp-server discussion #1257](https://github.com/github/github-mcp-server/discussions/1257); later versions sync on their own. **Requested 2026-12-03** — [comment](https://github.com/github/github-mcp-server/discussions/1257#discussioncomment-20113751). Check with `curl "https://api.mcp.github.com/v0.1/servers?search=globaldatabase"` (0 results on 2026-12-03). |
| [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | **No longer accepts third-party entries.** Its README now says the repo holds only the steering group's reference servers and directs readers to the MCP Registry — where we already are. Treat this one as satisfied elsewhere, not outstanding. |
| [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | **Out of scope.** Its CONTRIBUTING now limits it to servers with an installable package and sends remote-only servers to `awesome-remote-mcp-servers` (next row). Not pursued, checked 2026-11-26. |
| [punkpeye/awesome-remote-mcp-servers](https://github.com/punkpeye/awesome-remote-mcp-servers) | **PR open 2026-11-26** — [#6057](https://github.com/punkpeye/awesome-remote-mcp-servers/pull/6057), category Sales, Glama connector badge `com.globaldatabase/mcp`. CI passed (`endpoint-ok`, `has-connector`). Merge requires the opening account to have starred the repo; `global-database` has starred it. |
| [jaw9c/awesome-remote-mcp-servers](https://github.com/jaw9c/awesome-remote-mcp-servers) | **PR open 2026-11-26** — [#2865](https://github.com/jaw9c/awesome-remote-mcp-servers/pull/2865), table row, category Data Analysis, OAuth2.1. |
| [Cline MCP Marketplace](https://github.com/cline/mcp-marketplace) | **Not submitted yet, 2026-11-26.** The issue template requires ticking "I have tested that Cline can successfully set up this server using only the README.md", which has not been done, plus a 400×400 PNG logo (`logo.png` here is 856×856). Do the Cline test first, then open the issue and drag in a 400×400 resize. |
| [Agentic Card](https://www.agentic-card.com) | **Submitted 2026-11-26** through `POST /api/submit`, the same call the form makes, with no contact email: the MCP endpoint (evaluation `9aeacb92-96b4-4965-9090-106ed28c1b83`) and the A2A card (evaluation `12cb2106-51ca-4f65-b32b-fc14b3f7dc96`). Both still `pending` at submission. Check with `GET /api/evaluations/<id>`. |
| [mcpHQ awesome-mcp-servers](https://github.com/mcpHQ/awesome-mcp-servers) | **Listed** — `data/servers.json` on main already has an official Global Database entry (streamable HTTP, OAuth), added outside our PR. Our [#1165](https://github.com/mcpHQ/awesome-mcp-servers/pull/1165) was closed as a duplicate on 2026-12-08 after it went into conflict. |
| [Awesome MCP List](https://github.com/MobinX/awesome-mcp-list) | **Listed 2026-12-04**: the maintainer closed [#1610](https://github.com/MobinX/awesome-mcp-list/pull/1610) and added the entry directly (commit `af3fd2f`, Finance & Fintech). |
| [Best-of MCP Servers](https://github.com/tolkonepiu/best-of-mcp-servers) | **Merged 2026-12-01** — [#923](https://github.com/tolkonepiu/best-of-mcp-servers/pull/923), `projects.yaml`, data-platforms. Their README is regenerated by a scheduled job; not in it yet on 2026-12-03. Issues are disabled there; PRs only. Repo starred, as their CONTRIBUTING requires. |
| [ToolSDK MCP Registry](https://github.com/toolsdk-ai/toolsdk-mcp-registry) | **Merged 2026-12-02** — [#1715](https://github.com/toolsdk-ai/toolsdk-mcp-registry/pull/1715), `packages/data-platforms/global-database.json` as `@toolsdk-remote/global-database`, OAuth2. Repo starred (required). |
| [Kilo Marketplace](https://github.com/Kilo-Org/kilo-marketplace) | **PR open 2026-12-01** — [#900](https://github.com/Kilo-Org/kilo-marketplace/pull/900), `mcps/global-database/MCP.yaml`, category data. |
| [MCP.Directory](https://mcp.directory) | **Submitted 2026-12-01** through the form (repo URL + description, no email). Not auto-imported from the registry before that; promised within 24h. |
| [MCP Server Spot](https://www.mcpserverspot.com/servers/global-database) | **Listed 2026-12-01**, form, category Business, Official. |
| [mcprush](https://mcprush.com/globaldatabase/global-database-mcp) | **Listed 2026-12-08** without a submission: they added the remote server as "Global Database MCP" and emailed office@. Unclaimed; claiming is free (publisher tools, optional paid plans we do not use). |
| [Launch MCP](https://launchmcp.co/mcp/servers/global-database/mcp-server) | **Already listed** — found via their `/check` API on 2026-12-01; nothing submitted. |
| [TensorBlock MCP Index](https://github.com/TensorBlock/awesome-mcp-servers) | **Already listed** under Data Analysis & BI (found 2026-12-01). |
| [MCPServers.org](https://mcpservers.org/servers/global-database/mcp-server) | **Listed 2026-12-02** — submission approved (free queue), Finance, remote + OAuth, registry name `com.globaldatabase/mcp`. |
| [LobeHub MCP](https://lobehub.com/mcp/global-database-mcp-server) | **Listed** (found 2026-12-03): indexed from the GitHub repo without a submission, endpoint and OAuth 2.1 shown. Claiming it needs a LobeHub account; sign-up was blocked by a Cloudflare check in the automation browser. |
| [MCP Market](https://mcpmarket.com/server/global-database) | **Listed** (found 2026-12-07) without paying: the $69 remote-server submission was never made, so they indexed the repo on their own. Page title "Global Database: Company Data, Prospecting & KYB for AI Agents", links to `global-database/mcp-server`. |
| [ToolHive Registry](https://github.com/stacklok/toolhive-catalog) | **Not eligible**: open-source servers only; this server's implementation is proprietary. |
| [MCP Pub](https://mcp.pub/submit/) | **Submitted 2026-12-01** — "queued for editorial review", contact office@globaldatabase.com. |
| [AgenticSkills](https://agenticskills.io/submit?type=mcp) | **Submitted 2026-12-01** — Databases & Data, contact office@globaldatabase.com; they open a review issue on their side. |
| [MCP Server Hub](https://mcpserverhub.com/submit) | **Submitted 2026-12-01** (Tally form): "We'll review and display your MCP Server later." Contact office@globaldatabase.com; declined their paid promotion. |
| [MCP Atlas](https://mcpatlas.dev/submit) | **Broken form**: posts to a Formspree placeholder (`/f/xformid`) that returns 404, so nothing is saved. Retry later or use their About/Contact page. |
| [Google Connected Apps](https://developers.google.com/connected-apps/mcp) (Gemini app + Search) | **Interest form sent 2026-12-01** — Server-Side MCP, Business & CRM, public endpoint. Preview waitlist; Google contacts only selected partners. If selected: Connected Console registration and a domain token at `/.well-known/google-connected-apps`. |
| [Mistral Le Chat / Vibe connectors](https://help.mistral.ai/en/articles/393507-introduction-to-connectors) | **Contact form sent 2026-12-03** asking for the connectors partner team. The directory is curated by Mistral; there is no public submission form. |
| [Antigravity MCP Store](https://antigravity.google/docs/mcp) | **Forum answer 2026-12-09**: listings go through the [Antigravity Marketplace partner intake form](https://forms.gle/2EX5RFYPoJe1UgxR9), not forum threads ([topic](https://discuss.ai.google.dev/t/mcp-store-listing-request-global-database-remote-mcp-server-oauth/208998)). Requirements: `agy plugin validate` with zero errors and no unresolved warnings, a complete `plugin.json` (name, displayName, description, version, logo, `suggestedPrompts`, `author`), a README and a bundled logo; see [Publish to the Antigravity Marketplace](https://antigravity.google/docs/build-plugins#publish-to-the-antigravity-marketplace). 2026-12-11: `plugin.json` completed (`suggestedPrompts`, `author`, `license`, `repository`, `$schema`; unknown `categories` removed); `agy plugin validate` passes, leaving only the two expected warnings for other clients' files (`.mcp.json`, `mcp.json`). **Intake form submitted 2026-12-11** (Antigravity Plugin Interest Form; contact office@globaldatabase.com; plugin commitments accepted); Google follows up by email if they have questions. |
| [Sagargupta16/awesome-mcp-servers](https://github.com/Sagargupta16/awesome-mcp-servers) | **Listed 2026-12-03** — [#698](https://github.com/Sagargupta16/awesome-mcp-servers/pull/698) merged, Finance; shows on [their website](https://sagargupta.online/awesome-mcp-servers/?q=Global%20Database). |
| [sylviangth/awesome-remote-mcp-servers](https://github.com/sylviangth/awesome-remote-mcp-servers) | **PR open 2026-12-03** — [#562](https://github.com/sylviangth/awesome-remote-mcp-servers/pull/562), Data & Analytics. Hosted-only list from MindPal; large PR backlog. |
| [collabnix/awesome-mcp-lists](https://github.com/collabnix/awesome-mcp-lists) | **PR open 2026-12-03** — [#524](https://github.com/collabnix/awesome-mcp-lists/pull/524), Integrations & APIs, row 121. |
| [Piebald-AI/awesome-gemini-cli-extensions](https://github.com/Piebald-AI/awesome-gemini-cli-extensions) | **Listed 2026-12-04** — [#194](https://github.com/Piebald-AI/awesome-gemini-cli-extensions/pull/194) merged, 3rd-Party Services. |
| [Swarmnest](https://swarmnest.ai/submit/) | **Submitted 2026-12-03** — category MCP Servers, OAuth, Paid, contact office@globaldatabase.com; "Queued for review", hand-checked within about a day. |
| [mcptry](https://mcptry.com/servers/com.globaldatabase/mcp) | **Listed and claimed 2026-12-04** — listed automatically from the registry; claimed by the maintainer (verified-maintainer badge, +5 ranking points, downtime alerts to office@globaldatabase.com). Live status badge added to the README. |
| [ClaudePluginHub](https://www.claudepluginhub.com/tools/submit-plugin) | **Submitted 2026-12-03** as a marketplace (repo root, `.claude-plugin/marketplace.json`): "Submitted marketplace global-database/mcp-server for processing". |
| Account-gated: AIBase MCP, MCP Server Space, MCP Bundles | **Not submitted**: each requires signing in. |
| [HOL awesome-codex-plugins](https://github.com/hashgraph-online/awesome-codex-plugins) | **Listed 2026-12-04** — [#853](https://github.com/hashgraph-online/awesome-codex-plugins/pull/853) merged (Tools & Integrations), after the centralized scan of `codex/` met the 75/100 threshold. Next: claim it at [hol.org/guard/plugins](https://hol.org/guard/plugins?claim=global-database%2Fmcp-server) with "Continue with GitHub" from an account that maintains the repo; the dashboard shows trust score and installs. HOL Gold (priority review, badges) is paid; not needed. |
| [composio-community/awesome-claude-plugins](https://github.com/composio-community/awesome-claude-plugins) | **PR open 2026-12-04** — [#909](https://github.com/composio-community/awesome-claude-plugins/pull/909), Integrations. About 30 PRs open there; merges are infrequent. |
| Finance / OSINT / agent lists | **Merged 2026-12-04:** [aowang-ai/awesome-finance-agents #45](https://github.com/aowang-ai/awesome-finance-agents/pull/45) (README and README.zh-CN), [AIAnytime/Awesome-MCP-Servers #874](https://github.com/AIAnytime/Awesome-MCP-Servers/pull/874) (Finance & markets), [soxoj/awesome-osint-mcp-servers #231](https://github.com/soxoj/awesome-osint-mcp-servers/pull/231) (Company Intelligence). **Still open:** [georgezouq/awesome-ai-in-finance #430](https://github.com/georgezouq/awesome-ai-in-finance/pull/430). **Closed:** [Scottcjn/awesome-agents #126](https://github.com/Scottcjn/awesome-agents/pull/126) (2026-12-12, not merged), [aloth/awesome-ai-agents #176](https://github.com/aloth/awesome-ai-agents/pull/176) (2026-12-04, needs 100+ stars or a major organization) and [BlockRunAI/awesome-finance-mcp #200](https://github.com/BlockRunAI/awesome-finance-mcp/pull/200) (2026-12-05, wants servers "with some real-world adoption"). Resubmit both once the repo has more stars and public adoption. |
| [Pipedream](https://pipedream.com/apps) | **Requested 2026-12-04**: [issue #22767](https://github.com/PipedreamHQ/pipedream/issues/22767) and the in-app integration request form (updates to office@). We did not offer to build the components. |
| [n8n verified community nodes](https://creators.n8n.io) | **Manual review since 2026-12-11** — `n8n-nodes-globaldatabase@0.1.1` passed the automated review on 2026-12-04; the demo video (install from npm, credential test, the four operations, use as an AI Agent tool) was uploaded 2026-12-11. n8n says the review takes up to 4 weeks and always covers the latest npm version. Still under manual review on 2026-12-14. **2026-12-14: changes required** — 13 warnings from the lint rule `@n8n/community-nodes/non-required-fields-in-collection` (optional fields at the top level). Fixed in 0.2.0: optional fields moved into collections (`identifiers`, `options`, `additionalFields`), examples updated (PR #6 in n8n-nodes-globaldatabase). 0.2.0 was published from a laptop and refused ("must be published with an npm provenance statement"); **0.2.1 released 2026-12-15 through the tag workflow (`publish.yml`, `--provenance`) and resubmitted the same day** — manual review again, up to 4 weeks. Release only by pushing a `vX.Y.Z` tag; never `npm publish` locally. The npm account now uses passkey 2FA (npm no longer offers authenticator-app 2FA). **Approved 2026-12-16 and live in the creator portal 2026-12-17** (v0.2.1); integration page details filled in (logo, name, author, categories, description). **0.2.2 released 2026-12-17** (PR #7, tag `v0.2.2`): metadata only — the description now lists the four operations (it promised ownership data the node does not offer) and the package has 14 npm keywords. n8n picks up new versions automatically on its bi-weekly release. 963 npm downloads 2026-11-17 to 2026-12-16. |
| [n8n workflow templates](https://n8n.io/workflows/) | **Submitted 2026-12-11** — template "Query company details and financials with Global Database and OpenAI" (creator portal workflow 24783): four node operations plus an AI Agent using the node as a tool. Under review, 3–5 business days. Templates that use a community node may only be accepted once the node is verified. Rejected the same day as "not compatible with n8n 3.0" (n8n 3.0 removed AI Agent v1); updated to AI Agent 3.1, OpenAI Chat Model 1.3 and Chat Trigger 1.5, tested on n8n 3.5.6 and **resubmitted 2026-12-11** — under review again. **Rejected 2026-12-12** as "too basic to meet our publishing criteria". Replaced by three complete workflows in [n8n-nodes-globaldatabase/examples](https://github.com/global-database/n8n-nodes-globaldatabase/tree/main/examples) (supplier KYB screening, inbound lead qualification, weekly watchlist of registry and financial changes), tested on n8n 3.5.6; to be submitted from the creator portal one by one. **2026-12-14:** "Screen new suppliers for KYB risk with Global Database registry data" (`supplier-kyb-screening.json`) uploaded in place of the rejected template and **resubmitted for human review** (3–5 business days); the portal still shows the old title until the review. **Rejected again 2026-12-15** with the same "too basic" text, although the reviewed JSON was the 15-node KYB workflow. Plan: after the node is verified, submit the three example workflows as new templates with their own titles. **2026-12-17:** rebuilt as a fuller workflow, `company-research-briefs.json` (30 nodes): a research form finds the company by website or name and country, pulls up to three years of filed accounts and the official registry record, computes growth and margins in code, has OpenAI write a short brief, saves it to a Data Table and shows it on the form's last page; a chat agent with memory and four Global Database tools answers follow-up questions. Re-submitted on template 24783 — under review (3–5 business days). Not yet in the node repository (not run on a live n8n yet). **2026-12-18: template 24783 published** (n8n.io/workflows/24783; the page still shows the first title and description, to be updated later). `lead-qualification.json` submitted as template **25570** — under review. A creator who is not yet verified may have only one template in review at a time; verification needs 3 more published templates. Next: `supplier-kyb-screening.json`, then `watchlist-change-monitor.json`, one after the other. `company-research-briefs.json` added to the node repository (PR #8). **25570 rejected twice as "too basic"** (15- and 28-node versions). **2026-12-23:** added a chat sales assistant (memory, Data Table tools over the saved Leads, four Global Database tools), as in the published 24783; 39 nodes; re-submitted, under review. |
| [Composio](https://request.composio.dev/boards/tool-requests/posts/global-database-company-data-kyb) | **Toolkit request posted 2026-12-04** (vendor-hosted MCP + REST v2). |
| [Clay](https://www.clay.com/) data provider | **Applied 2026-12-04** (data-provider form, API integration, interested in reselling through Clay's marketplace; pricing per endpoint to be agreed). Clay's Data Partnerships team follows up; integrations typically take 30–60 days. |
| [Outreach Marketplace](https://www.outreach.ai/partners/marketplace-partners) | **API access granted 2026-12-11** (request 722441), after we answered their questions on 2026-12-11. Outreach is setting up a sandbox account (separate invitation email); the OAuth app is then created at developers.outreach.io/apps. Listing on the Outreach Marketplace needs a demo to their Galaxy Ecosystem product team and a beta with at least 5 customers. The sandbox invitation never arrived; Outreach auto-closed the ticket on 2026-12-16 and we replied the same day asking them to resend it. |
| Microsoft Power Platform certified connector (Power Automate / Power Apps / Logic Apps) | **Package prepared 2026-12-04** (REST API v2, 10 operations, Swagger 2.0 + apiProperties + icon + readme; validated offline). Still needed: live test calls in a Power Platform environment, solution packaging, PR to `microsoft/PowerPlatformConnectors` (`dev`), Partner Center offer. The existing Copilot Studio connector exposes only `InvokeMCP`, which flow makers cannot use. |
| S&P Global Marketplace — Data Provider Program | **Questionnaire drafted, not submitted**: needs data-team facts (history, update frequency, point-in-time, coverage) and a decision on redistribution rights. |
| [Glama](https://glama.ai/mcp/servers/global-database/mcp-server) | **Listed**, as the remote connector and as this GitHub repo. `glama.json` (maintainer `global-database`) added 2026-12-04 so the repo listing can be claimed. |
| [Langdock](https://langdock.com/) | **Follow-up sent 2026-12-04** from office@ in reply to their support: official/hosted confirmation, free-account test access (no secrets), logo, example tasks, plan requirements. Listing depends on customer demand and their testing. |
| Gemini: Google Cloud Marketplace / Gemini Enterprise Agent Gallery | Case 78309991 closed by Google 2026-12-04 (no Partner Development Manager assignments). Marketplace case 78434517 (2026-12-07, nomination request) answered 2026-12-08: the route is Marketplace Vendor Agreement (signed) → Solution Validation → Technical Integration, and the Solution Validation team gives the Agent Gallery nomination steps. **Solution Validation resubmitted 2026-12-10** (SaaS route, free listing, agent on Cloud Run + Vertex AI); **Answered 2026-12-11 (case 78604252): the Solution Validation form is closed for AI agents.** Listing now goes through an Agent Factory nomination that a Google Account Manager or Partner Development Manager submits internally ([prep guide](https://services.google.com/fh/files/misc/agent_factory_nomination_prep_guide.pdf)); Google also asks for a pitch deck or solution brief. Replied the same day: confirmed the AI Agent route, said no PDM is assigned and asked them to route the nomination; Google answered that a PDM is "outside the scope of Solution Validation" and pointed to Partner Support. **Partner Support case 78607156 opened 2026-12-11** asking for a PDM or the team that handles Agent Factory nominations, with the two-page nomination brief attached; the same brief sent to our Google contact the same day. **Answered 2026-12-14: case 78607156 closed as a duplicate.** Google no longer assigns PDMs on request (assignment is automatic, by Partner Advantage tier and performance), and Agent Factory requires an internal Google sponsor (PDM or Field Sales); there is no direct submission path. Replied on 78604252 the same day asking the Marketplace team to sponsor the nomination or continue as a standard free SaaS listing without the Agent Gallery; asked our Google contact to sponsor it. Meanwhile any Gemini Enterprise customer can add the agent or the MCP connector themselves ([guide](gemini-enterprise/README.md)). Earlier: Agent Factory case 76184471 auto-closed 2026-10-12. No reply from Google on 78604252 or from our Google contact as of 2026-12-14 evening. **2026-12-14 15:14:** Google repeated that PDMs are assigned automatically and Agent Factory needs an internal sponsor. Asked the same day (16:22) whether a standard free SaaS Marketplace listing is possible without the Agent Gallery; Google answered that it is under internal review and will follow up on the case. No further reply as of 2026-12-17. **2026-12-14 20:29 (read 2026-12-18), case 78604252:** free listings are not offered for SaaS; a SaaS listing needs an updated architecture diagram, active customers and Marketplace billing; AI agents need the Agent Factory nomination. Not answered yet (decision on a paid listing pending). **2026-12-18: the MCP connector works in Gemini for business** (enterprise.gemini.google.com): added from gemini.admin.google.com → Library → Connectors → Add MCP Server (OAuth 2.0, PKCE on, HTTP Basic on); in the normal chat Gemini called `get_company_by_website`, `get_company_financials` and `kyb_financial` on its own for "the company behind tesco.com". The Gemini connector catalog (278 entries) lists data providers such as ZoomInfo, Apollo and CB Insights, plus a few unverified third-party MCP connectors (Contract-Factory, EstimateKit); being in the Official MCP Registry is not enough to appear. Asked the same day how to be listed: Partner Support case **78866806**, Workspace/Gemini support case **78866865**, and an email to our Google contact asking for a Gemini factory sponsor. |
| IBM watsonx Orchestrate catalog | **MCP server published as BYOL on 2026-12-14** — the "Create BYOL listing" option appeared in IBM Partner Center; product "Global Database" (MCP Server BYOL), server `https://mcp.globaldatabase.com/mcp`, OAuth2 Authorization Code with a static, PKCE-exempt IBM client; publish request sent, IBM release pipeline up to 3 weeks. The older paid MCP product (created 2026-09-30, WXO Cloud Listing Agreement still in review) is left untouched pending IBM's advice. **A2A agent** listed as product "Global Database Agent" (Agent BYOL, external agent, A2A 0.3.0) after accepting the wxO Catalog Listing Agreement; the agent card now declares a 0.3.0 interface. TSV validation file emailed to IBMAgentConnect@ibm.com on 2026-12-14; still owed: test-account credentials for IBM QA, and the "Request approval" step (button not shown yet). **2026-12-16:** IBM Agent Connect support confirmed the agent card (A2A 0.3.0 now listed first) and the TSV file; test-account credentials go only through a secure method IBM QA will provide, never by email. **2026-12-17:** both BYOL products re-submitted for publishing — "Global Database Agent" (Agent BYOL) and "Global Database" (MCP Server BYOL) are now **"Waiting to publish"**; the paid MCP product stays unchanged. **2026-12-18:** Partner Plus case TS023641710 cancelled by IBM (Partner Support Desk cannot help; a product case would be needed). Both BYOL products still "Waiting to publish". |
| Gemini: Google Connected Apps (Gemini app, AI Mode) | Interest form sent 2026-12-01. **Waitlisted 2026-12-07**: Google cannot support the integration in this preview phase; we stay on the waitlist. |
| [Gemini CLI extension gallery](https://geminicli.com/extensions/) | **Listed** (verified 2026-12-06): `global-database` v0.2.1 from `global-database/mcp-server`, with MCP. |
| [a2acards.com](https://a2acards.com) (A2A) | **Listed**: [stliu/a2acards#1](https://github.com/stliu/a2acards/issues/1) closed as completed 2026-12-01; the agent card is in `registry/sources.json`, Data & Research. |
| [A2A Registry](https://a2aregistry.org/agents/3ce7e8f2-71ee-4f23-9d0f-2b9eca180ec7) (A2A) | **Listed** (found 2026-12-07), id `3ce7e8f2-71ee-4f23-9d0f-2b9eca180ec7`: conformance passed, health check green on 2026-12-07. We never submitted it ourselves (the `/submit` form had no public endpoint), so the entry is unclaimed. |
| [Antigravity MCP Store](https://discuss.ai.google.dev/t/mcp-store-listing-request-global-database-remote-mcp-server-oauth/208998) | 2026-12-09: a forum member pointed to the partner intake form (see the row above); the forum is not the submission route. |
| [AllMCPs](https://allmcps.com/mcp/global-database) claim | Not done: claiming needs an AllMCPs account (GitHub sign-in or an emailed code). |
| Docker MCP Catalog (test access) | **Credentials form sent 2026-12-04** (OAuth + free account, no shared secret) and noted on [PR #5074](https://github.com/docker/mcp-registry/pull/5074). |
| [Raycast MCP Registry extension](https://github.com/raycast/extensions/tree/main/extensions/model-context-protocol-registry) | **Listed 2026-12-08** — [raycast/extensions#34397](https://github.com/raycast/extensions/pull/34397) merged; `global-database` is a built-in entry (direct HTTP to `https://mcp.globaldatabase.com/mcp`, `mcp-remote` fallback). Raycast offers store credits/swag if the GitHub account is linked to a Raycast account; optional. |
| [Kiro registry](https://kiro.dev/registry/submit/?type=mcp) | **Submitted 2026-12-04** (accepted Kiro Registry Publisher Terms); README has the Add to Kiro badge. Reply to office@. |
| Windsurf (Devin Desktop), Zed, JetBrains, Warp, LM Studio, TypingMind, Continue | **No vendor submission route** (checked 2026-12-04). Zed moved to the Official MCP Registry; the Continue hub appears to be gone. |
| [Make](https://apps.make.com/mcp-client) | **No public route** to the MCP Client's verified-servers list; the Technology Partner Program requires a published Make app first. |
| Lists gated on stars or license | AlexMili/Awesome-MCP (10+ stars, detected license) and VoltAgent/awesome-agent-skills (community usage) declined on their own rules; the license is now detected as MIT. |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | **Not submitted**: recommendations must be filed by a person through the web issue form; agent or `gh` submissions risk a ban. |
| [Tons of Skills marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace) | **Not submitted**: needs a submission issue, then a `sources.yaml` PR, and every SKILL.md must carry their 8 frontmatter fields and 7 body sections, which ours do not. |
| [claude-plugins.dev](https://claude-plugins.dev) | **Unavailable** on 2026-12-04 (`DEPLOYMENT_DISABLED`); it indexes public GitHub plugins on its own when up. |
| [MCP Server Finder](https://www.mcpserverfinder.com/), [Langdock](https://langdock.com/), [PickAPlugin](https://pickaplugin.com/) | **Emailed 2026-12-03** from office@ (info@mcpserverfinder.com, support@langdock.com, hello@pickaplugin.com). |
| [Docker MCP Catalog](https://github.com/docker/mcp-registry) | **PR open since 2026-09-12** — [#5074](https://github.com/docker/mcp-registry/pull/5074) (`servers/global-database`, remote, OAuth). No review from the Docker team yet; Docker asks for test credentials through [their form](https://forms.gle/6Lw3nsvu2d6nFg8e6), not sent yet. |
| [AllMCPs](https://allmcps.com/mcp/global-database) | **Listed** (found 2026-12-04): indexed automatically from the repo. Claiming needs a README badge, website badge or DNS TXT record. |
| [goose extensions directory](https://github.com/aaif-goose/goose) | **Closed to new entries**: goose retired `servers.json` in favour of the Official MCP Registry, where the server is already published. |
| [mcpub.dev](https://mcpub.dev) | **Not submitted**: their `submit` tool requires `https://mcp.globaldatabase.com/.well-known/mcp.json` to exist (any content); it returns 404 today. |
| Perplexity — curated connector catalog | **No self-serve submission exists.** Confirmed 2026-09-11 against the Help Center and two open threads on `community.perplexity.ai` asking the same question with no official answer beyond "use the custom connector." The custom-connector route (per-user, self-serve, already live) is documented in `README.md`. Curated-catalog entries seen in the wild (Semrush, PitchBook "Essential Partner", Canary Data) are negotiated business partnerships, not technical submissions — contact is `partnerships@perplexity.ai`. Not attempted. **Update 2026-12-03:** email sent to partnerships@perplexity.ai asking for a curated-connector contact. |
| Microsoft Copilot Studio — MCP server certification | **Published 2026-10-13** — https://marketplace.microsoft.com/en-us/product/WA200012567 (submitted 2026-09-11, resubmitted 2026-10-06). Internal notes (Partner Center IDs, Key Vault, credentials) kept locally, not in this repo. |

## 4b. Visual Studio Marketplace — the VS Code route that is actually open

Separate from the gallery row above, and worth keeping straight. `github.com/mcp` is a
curated catalogue with no submission route. **Visual Studio Marketplace is self-serve**, and
the way an MCP server reaches it is wrapped in an extension: `vscode-extension/` in this
repo is that wrapper.

It contributes `mcpServerDefinitionProviders` in `package.json` and implements
`vscode.lm.registerMcpServerDefinitionProvider`, handing VS Code the remote URL. Nothing is
spawned locally and no API key is stored — VS Code drives the OAuth flow against the
server's own metadata. Precedents on the Marketplace: Microsoft's Azure MCP Server and the
PostgreSQL extension.

**One correction worth keeping.** The published guide at
<https://code.visualstudio.com/api/extension-guides/ai/mcp> shows
`new vscode.McpHttpServerDefinition({ label, uri, version })` — an options object. The
shipped API does not accept one; it is positional,
`constructor(label: string, uri: Uri, headers?, version?)`, and the documented form fails to
compile with `TS2554: Expected 2-4 arguments, but got 1`. Build against `@types/vscode`
rather than the guide.

Publishing, once a publisher account exists on Azure DevOps:

```bash
cd vscode-extension
npm install
npx @vscode/vsce package --no-dependencies   # produces the .vsix, verified
npx @vscode/vsce publish                     # needs a Personal Access Token
```

Keep `vscode-extension/package.json` `version` in step with the other manifests — it is an
eighth place the version is declared, and `scripts/check_manifests.py` already checks it
(`check_versions` and `check_vscode_extension`).

## 5. Release checklist

1. Bump `version` in `server.json`, `plugin.json`, `.cursor-plugin/plugin.json`,
   `.claude-plugin/*.json`, `gemini-extension.json` — keep them identical.
2. Update the tool table in `README.md` if tools changed.
3. Validate **both** manifests. `claude plugin validate <path> --strict` picks one target,
   and `.claude-plugin/marketplace.json` wins when it exists — so that command alone never
   checks `plugin.json`. To cover it, copy the repo to a temp directory, delete
   `marketplace.json` from the copy, and validate that. Both must pass.
4. Tag: `git tag v0.2.1 && git push origin v0.2.1` → the workflow publishes to the registry.
   The registry is append-only on versions: a published version cannot be replaced with
   different content, only superseded, so a mistake is fixed by bumping again.
   `description` is capped at **100 characters** by the registry schema — the long product
   copy belongs in the per-client manifests, not here.
5. Confirm the registry entry with the `curl` above.
