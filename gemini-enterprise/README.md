# Global Database in Gemini Enterprise

Gemini Enterprise admins can add Global Database to their own Gemini Enterprise app today,
without waiting for a catalog listing. There are two ways in:

| | A2A agent | MCP connector |
|---|---|---|
| What users get | A ready-made **Global Database Agent** with 13 skills: KYB checks, financials, ownership, decision makers, lead lists, supplier onboarding, comparisons | The Global Database tools. In Gemini for business they work in the normal chat; in the earlier Gemini Enterprise app, through an agent the user builds |
| Editions | Gemini Enterprise Standard or Plus (A2A agents are a Google **Preview** feature) | Gemini for business (`enterprise.gemini.google.com`); Gemini Enterprise Business, Standard and Plus |
| Where the admin sets it up | Google Cloud console → Gemini Enterprise → your app → **Agents** | Gemini for business: `gemini.admin.google.com` → **Library → Connectors**. Earlier app: **Settings & help → Team → Connected apps** |
| Endpoint | `https://a2a.globaldatabase.com` | `https://mcp.globaldatabase.com/mcp` |

Both ways, each person signs in with their **own Global Database account** (OAuth), so every
request runs under that person's subscription and permissions. Global Database stores no
Gemini data, and the agent only reads; it does not change anything in your systems.

## Before you start

[Contact us](https://www.globaldatabase.com/contact-us) for your company's **Client ID** and
**Client Secret**. Gemini Enterprise asks for them when you add the agent or the connector.
We issue one pair per company; the same pair works for both ways.

Every user needs a Global Database account. They can create a free one on the sign-in page.

## Option A: A2A agent (Standard and Plus)

You need the **Gemini Enterprise Admin** role, the Discovery Engine API enabled, and an
existing Gemini Enterprise app.

1. In the Google Cloud console, open **Gemini Enterprise** and click the name of your app.
2. Click **Agents → Add Agents**. Under *Choose an agent type*, click **Add** next to
   **Custom agent via A2A**.
3. In **Agent card JSON**, paste the contents of
   [`agent-card.json`](agent-card.json) from this folder.
4. Click **Preview agent details → Next**.
5. On the authorization step (do **not** click *Skip & Finish*), enter:

   | Field | Value |
   |---|---|
   | Client ID | the Client ID we gave you |
   | Client secret | the Client Secret we gave you |
   | Authorization URI | `https://mcp.globaldatabase.com/authorize?response_type=code` |
   | Token URI | `https://mcp.globaldatabase.com/token` |
   | Scopes | `openid profile email offline_access` |

6. Click **Finish**. **Global Database Agent** now appears in the app's agent list.

**For users:** open the Gemini Enterprise web app, choose **Global Database Agent** from the
agents list and ask a question. The first time, Gemini Enterprise asks you to authorize
access: sign in with your Global Database account.

Try:

- *Run a KYB check on Tesco PLC: officers, shareholders and beneficial owners.*
- *Vendor onboarding check for the company with VAT number GB220430231.*
- *Find 10 software companies in Germany with 50 to 200 employees, with a decision maker
  and their contact details for each.*

## Option B: MCP connector in Gemini for business

For teams that open Gemini at `enterprise.gemini.google.com`. The connector works in the
normal chat: Gemini calls the Global Database tools on its own when a question needs them.

1. **Admin:** open `gemini.admin.google.com` (or **Settings → Manage Gemini** in Gemini), go to
   **Library → Connectors** and click **Add MCP Server**.
2. **Admin:** fill in the connector:

   | Field | Value |
   |---|---|
   | Name | Global Database |
   | Server URL | `https://mcp.globaldatabase.com/mcp` |
   | Authentication settings | OAuth 2.0 |
   | Client ID / Client secret | the pair we gave you |
   | Authorization URL | `https://mcp.globaldatabase.com/authorize` |
   | Authorization URL Parameters | *(leave empty)* |
   | Token URL | `https://mcp.globaldatabase.com/token` |
   | Scopes | `openid profile email offline_access` |
   | Enable PKCE Support | on |
   | Use HTTP Basic Authentication | on |

3. **Admin:** click **Verify** and sign in. When it shows **Verified**, click **Create**, choose
   whether Gemini may run the tools without asking (**Allow**) or must ask each time (**Ask**),
   and click **Save**.
4. **Everyone:** open **Customize → Connectors**, find **Global Database**, click **Connect**
   and sign in with your Global Database account.
5. **Check:** in a normal chat ask *"What is the registration number, status and latest filed
   turnover of the UK company behind tesco.com?"* The answer shows Global Database steps while
   it runs.

## Option C: MCP connector in the earlier Gemini Enterprise app

1. **Admin:** in the Gemini Enterprise web app, open **Settings & help → Team → Manage team →
   Connected apps** and click **Add MCP Server**.
2. **Admin:** fill in the connection:

   | Field | Value |
   |---|---|
   | Server URL | `https://mcp.globaldatabase.com/mcp` |
   | Name | Global Database |
   | Authentication | OAuth 2.0 |
   | Authorization URL | `https://mcp.globaldatabase.com/authorize` |
   | Token URL | `https://mcp.globaldatabase.com/token` |
   | Auth URL Parameter | *(leave empty)* |
   | Client ID / Client Secret | the pair we gave you |
   | Scopes | `openid profile email offline_access` |

3. **Admin:** click **Add**, then make sure **Global Database** is switched on under
   **Enabled for team**.
4. **Everyone:** in a chat, open **Sources** (the puzzle icon next to the message box), find
   **Global Database**, click **Connect** and sign in with your Global Database account.
5. **Everyone:** click **New agent**, describe what it should do (for example *"Answer
   company and people questions with the Global Database connector"*) and make sure
   **Global Database** is among its tools. Use this agent for Global Database questions: in
   the main chat, Gemini Enterprise may answer from Google Search instead of calling the
   connector.
6. **Check:** open the agent and ask *"Look up the company behind tesco.com"*. The answer
   shows a Global Database step while it runs.

## Good to know

- **Catalog listing.** A one-click listing in the Gemini connector catalog and the Agent Gallery
  is in progress with Google. Until then, use the steps above; nothing changes for users once
  the listing exists.
- **Updates.** The agent is hosted and updated by Global Database. If new skills are added,
  re-paste the latest [`agent-card.json`](agent-card.json) to show them in the agent's details.
- **"Security policy violation".** Gemini's own content filter sometimes blocks a reply that
  includes business contact details. Asking again usually works.
- **Support:** office@globaldatabase.com
