# Pytch Plugin

Connect [Pytch](https://pytch.cc) directly to your AI workspace to inspect PR campaigns, review journalist threads, and co-write personalized media pitches—while keeping final approval and sending strictly under human control.

## What's Included

- **Remote MCP Server (`https://pytch.cc/api/mcp`)**: Connects over Streamable HTTP with 1-click **OAuth 2.1 + PKCE** sign-in (RFC 9728 / RFC 8414 / RFC 7591 Dynamic Client Registration). No local Python installation or API keys in URLs required.
- **`pytch-outreach` Skill (`/pytch-outreach`)**: Structured workflow for loading campaign positioning briefs, respecting regional orthography (such as Swiss German `ss`), reviewing journalist threads, and saving pitch drafts.
- **Safety Rules (`rules/AGENTS.md`)**: Enforces read + draft-only boundaries and prevents hallucinated contacts or premature sending claims.

## Security & Human-in-the-Loop Model

- **Read + Draft-Only Scopes**: OAuth consent grants only `read_only` or `read_and_draft` access. Email-sending endpoints and account management routes are blocked.
- **Optional Per-Project Isolation**: During OAuth authorization on `https://pytch.cc/oauth/authorize`, you can restrict the AI session to a single PR campaign or allow access across all your projects.
- **AI Drafts Review Queue**: Every pitch saved via `save_contact_draft` or `add_project_contact` is marked as `external_ai` (`pending_review`) and appears in Pytch's **AI Drafts** tab for manual review and sending.
- **Instant Revocation**: Disconnect any connected AI session anytime in Pytch under **Account Settings → API & MCP → Connected AI Apps (OAuth 2.1)**.

## Available MCP Tools

| Tool | Access | Description |
| :--- | :--- | :--- |
| `list_projects` | Read | List active Pytch PR projects and campaign metadata |
| `get_project_brief` | Read | Fetch compact Markdown brief with positioning, orthography settings, and outreach contacts |
| `list_project_contacts` | Read | List project contacts with tier, fit score, status, and existing subject/pitch drafts |
| `add_project_contact` | Draft | Add a media contact (with optional subject/pitch draft) without sending |
| `save_contact_draft` | Draft | Save or update subject, pitch, follow-up draft, or notes for an existing contact in the review queue |
| `get_project_statistics` | Read | Get outreach metrics (`total_contacts`, `sent`, `opened`, `replied`, `converted`, `ai_drafts_pending_review`) |
| `get_contact_thread` | Read | Read full outbound and inbound email message history by `thread_id` or `result_id` |
| `list_email_accounts` | Read | List configured sender mailboxes and assigned project IDs |

## Quickstart

1. Install and enable the plugin.
2. When prompted, complete **OAuth 2.1** sign-in at `https://pytch.cc/oauth/authorize` and select your target project scope.
3. Run `/pytch-outreach` or pick one of the starter prompts to begin drafting pitches.
