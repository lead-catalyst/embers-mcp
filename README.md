# Embers MCP Server

[![Embers MCP connector](https://glama.ai/mcp/connectors/com.useembers/embers/badges/score.svg)](https://glama.ai/mcp/connectors/com.useembers/embers)

Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) manifests, plugin configs, and client setup guides for **[Embers](https://useembers.com/agents/)** (`com.useembers/embers`).

Embers watches LinkedIn engagement (your posts, your comments, watched profiles, and tracked keywords), scores every engager against your ideal customer profile (ICP), and keeps a ranked queue of warm leads. Connect any MCP-compatible AI assistant to work your queue, research buyers, draft openers, plan content, and review Outreach and Commenting Agents in plain English.

- **Remote MCP Endpoint (Streamable HTTP):** `https://mcp.useembers.com/mcp`
- **Server Card:** `https://mcp.useembers.com/.well-known/mcp/server-card.json`
- **Authentication:** OAuth 2.1 with PKCE (`S256`), Dynamic Client Registration (DCR), and Client ID Metadata Documents (CIMD). No API keys or LinkedIn passwords required.
- **Documentation & Client Guides:** [useembers.com/agents](https://useembers.com/agents/) and [MCP Help Guide](https://useembers.com/help/integrations/mcp/)

## Quick Connect

### Cursor (One-Click or `mcp.json`)

[Add Embers to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=embers&config=eyJ1cmwiOiJodHRwczovL21jcC51c2VlbWJlcnMuY29tL21jcCJ9)

Or add to `.cursor/mcp.json` / `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "embers": {
      "url": "https://mcp.useembers.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http embers https://mcp.useembers.com/mcp
```

### Claude (Web & Desktop)

1. Open **Settings -> Connectors -> Add custom connector**.
2. Enter **Name:** `Embers` and **Remote MCP server URL:** `https://mcp.useembers.com/mcp`.
3. Click **Connect** and approve access in Embers via OAuth 2.1.

### ChatGPT

1. Open **Settings -> Apps & Connectors -> Create**.
2. Paste `https://mcp.useembers.com/mcp` and choose **OAuth**.
3. Sign in to your Embers account to authorize scopes.

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "embers": {
      "type": "http",
      "url": "https://mcp.useembers.com/mcp"
    }
  }
}
```

### Gemini CLI

Add to `~/.gemini/settings.json` (or install this repo as a Gemini CLI extension):

```json
{
  "mcpServers": {
    "embers": {
      "httpUrl": "https://mcp.useembers.com/mcp"
    }
  }
}
```

## Available Tools (41)

All write tools that affect multiple leads, approve sends/comments, or spend credits are **confirm-gated**: calling them without `confirm: true` returns a dry-run preview first.

### Leads, Queue & Companies
- `list_accounts`: List accessible Embers workspaces and connected destinations
- `workspace_summary`: Dashboard lead counts, outreach pipeline, and recent notifications (available on Free preview and paid plans)
- `today_queue`: Ranked leads needing action today with reasons and next steps (capped to 3-lead preview on Free; full queue on paid plans)
- `search_leads`: Search and filter leads by ICP score, status, source, company, title, and recency
- `search_social_intent`: Find buyers posting about a topic on LinkedIn
- `get_lead`: Full lead record, engagement history, score explanation, and draft opener
- `list_companies`: Engaged companies grouped across leads
- `get_company_activity`: All engaged people and touched posts at a company
- `reveal_contact`: Verified email and phone lookup (confirm-gated)
- `write_opener`: Draft a personalized LinkedIn opener grounded in the lead's engagement
- `icp_feedback`: Record thumbs-up / thumbs-down fit feedback on a lead
- `update_lead_status`: Mark contacted, replied, call booked, closed, not interested, notes, and follow-up date
- `push_leads`: Send leads to Slack, HubSpot, Salesforce, Pipedrive, Attio, Notion, Google Sheets, HeyReach, Instantly, Smartlead, or Emelia (confirm-gated)
- `block_company`: Add a company to your workspace blocklist (confirm-gated)

### Content Strategy, ICP & Signal Sources
- `post_performance`: See which posts generated the most ICP leads
- `content_strategy_brief`: Themes, hooks, and content gaps from high-fit engagers
- `list_sources`: List watched LinkedIn profiles, tracked keywords, and qualified posts
- `profile_stats`: Follower, posting cadence, engagement rate, and ICP yield metrics for watched profiles
- `update_sources`: Watch profiles, track keywords, or qualify posts (confirm-gated)
- `get_icp`: Read your current Ideal Customer Profile and change history
- `preview_icp_update`: Preview edits to your ICP before applying
- `update_icp`: Save ICP changes (confirm-gated)
- `undo_icp_change`: Revert the previous ICP change (confirm-gated)

### Outreach Agent
- `list_campaigns`: List Outreach campaigns and statuses
- `campaign_results`: Acceptance, reply, and booking performance by campaign
- `campaign_queue`: Inspect leads queued in an Outreach campaign
- `list_pending_approvals`: Review connection notes and messages waiting for approval
- `list_inbox_threads`: Search and read LinkedIn Outreach inbox threads
- `create_campaign`: Create a draft Outreach campaign
- `pause_campaign`: Pause a running Outreach campaign (confirm-gated)
- `enroll_leads_in_campaign`: Add leads to an Outreach campaign (confirm-gated)
- `approve_outreach_draft`: Approve one waiting note or message after explicit confirmation (confirm-gated, `outreach:approve`)
- `draft_inbox_reply`: Save a reply draft in the Outreach Inbox (confirm-gated)

### Commenting Agent
- `list_comment_queue`: Inspect posts and comment drafts waiting for review
- `comment_performance`: Measure reactions, replies, and leads earned from comments
- `update_comment_settings`: Update Commenting Agent settings and posting mode (confirm-gated)
- `update_comment_team`: Update target people and topics for the Commenting Agent
- `draft_comment`: Generate or redraft comments on a target post (confirm-gated)
- `skip_comment`: Skip a queued post
- `undo_comment`: Undo a recent comment action
- `approve_comment`: Approve one queued comment after explicit confirmation (confirm-gated, `commenting:approve`)

## Built-in Prompts (4)

- `daily_review`: Work today's top leads and due follow-ups
- `icp_checkup`: Audit ICP performance against recent engagers
- `weekly_pipeline`: Weekly pipeline and post performance review
- `content_brief`: Plan next week's LinkedIn posts from buyer signals

## Safety, Data Sources, Legal Basis & Opt-Outs

- **Authentication & Audit:** OAuth 2.1 with PKCE (`S256`), short-lived access tokens (1 hour), rotating refresh tokens (30 days), and one-click revocation in Embers Settings. Every tool call is logged for 90 days in **Settings -> Connected apps**.
- **Public Activity Only (No Covert Recording):** Embers does not record private conversations, calls, screens, or non-public behavior. It only reads publicly visible professional posts and public engagement that authors and commenters intentionally published publicly.
- **Data Sources & Legal Basis:** Lead profiles and engagement context come from publicly available professional activity; optional B2B contact details (email and phone) come from third-party B2B contact enrichment providers and are only fetched when explicitly confirmed via `reveal_contact`. Data is processed on behalf of the workspace owner under legitimate interest for B2B sales and professional networking (GDPR Art. 6(1)(f)).
- **How Listed People Opt Out or Request Removal:** Any individual listed in Embers can opt out or request removal at any time by emailing `viraj@useembers.com` or submitting a request at [useembers.com/contact](https://useembers.com/contact/). Confirmed requests are removed and added to the suppression list.
- **Outreach Opt-Outs & Human Approval:** No tool deletes data, starts a campaign, or sends messages/comments without explicit user approval. When a recipient replies "not interested", asks to stop, or opts out (or when a user marks `not_interested` or `block_company` via MCP), all scheduled follow-ups stop immediately and future outreach to that person or company is suppressed.
- **Privacy Policy:** [useembers.com/privacy](https://useembers.com/privacy/) (see Section 3: AI Assistant Connections)
- **Terms of Service:** [useembers.com/terms](https://useembers.com/terms/)
- **Support:** `viraj@useembers.com` or [useembers.com/contact](https://useembers.com/contact/)
