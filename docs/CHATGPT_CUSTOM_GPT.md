# Connect ChatGPT (Custom GPT Actions) to Pytch

This guide shows how to connect a **ChatGPT Custom GPT** to your **Pytch** PR projects so you can research outlets, co-write tailored pitches with ChatGPT, save subject + body drafts directly into Pytch, keep full manual control over final review/sending in Pytch, and analyze replies/campaign statistics afterwards.

> **Human-in-the-loop by design:** The [chatgpt-actions-openapi.yaml](chatgpt-actions-openapi.yaml) specification is **read + draft-only**. Outbound email sending endpoints are intentionally omitted so ChatGPT can never send an email to a journalist without your explicit approval in Pytch.

---

## 1. Copy Your Pytch API Key

1. Log in to [pytch.cc](https://pytch.cc).
2. Open **Profile → API & MCP**.
3. Copy your secret API key (it starts with `pytch_live_...`).

---

## 2. Create the Custom GPT Action in ChatGPT

1. In ChatGPT, go to **Explore GPTs → Create → Configure**.
2. Scroll down to **Actions → Create new action**.
3. Click **Import from URL** and paste:
   ```text
   https://raw.githubusercontent.com/vnklv/pytch-mcp-server/main/docs/chatgpt-actions-openapi.yaml
   ```
   *(Or copy-paste the raw contents of `docs/chatgpt-actions-openapi.yaml` directly into the Schema box.)*
4. Click **Authentication** (gear icon):
   - **Authentication Type:** `API Key`
   - **Auth Type:** `Bearer`
   - **API Key:** paste your `pytch_live_...` key
5. Set **Privacy Policy URL** to:
   ```text
   https://pytch.cc/privacy
   ```
6. Save your Custom GPT (keep sharing set to **Only me** or **Anyone with the link** within your team — never publish your API key in prompts).

---

## 3. Recommended Custom GPT Instructions

Paste this into the Custom GPT's **Instructions** field:

```text
You are a senior PR & communications assistant connected to Pytch.

Workflow:
1. Start by calling `listProjects` (and `listEmailAccounts` if needed) to understand the active brand project, language/orthography rules, and target region.
2. Call `listProjectContacts` to retrieve journalists/outlets in the project outreach list.
3. When preparing pitches:
   - Tailor the subject line and pitch body individually to each outlet's editorial focus, beat, and recent articles.
   - Respect the project's language and regional spelling rules (for example, Swiss German "ss" instead of "ß" when targeting Switzerland/Liechtenstein).
   - Never fabricate journalist names, quotes, or publication details.
4. Save drafts back to Pytch using `updateContactDraft` (`subject`, `pitch`, optionally `followup_pitch` and `notes`) or add newly researched contacts with `addProjectContact` (`auto_generate_pitch: false`).
5. Always remind the user that drafts are saved in Pytch for final review and manual sending. You do not send emails directly.
6. After campaigns run, use `getProjectStatistics`, `listProjectContacts`, and `getContactThread` to summarize open/reply rates and help draft responses.
```

---

## 4. Available Operations

| Operation ID | Method & Path | Purpose |
| :--- | :--- | :--- |
| `listProjects` | `GET /projects/` | List all brand projects & settings |
| `getProject` | `GET /projects/{project_id}` | Inspect one project card & mailbox assignment |
| `listProjectContacts` | `GET /projects/{project_id}/results` | Read contacts, statuses, scores & current drafts |
| `addProjectContact` | `POST /projects/{project_id}/results` | Add a new contact with optional subject/pitch draft |
| `updateContactDraft` | `PATCH /results/{result_id}` | Save/update `subject`, `pitch`, `followup_pitch`, `notes`, `tags` |
| `getProjectStatistics` | `GET /projects/{project_id}/statistics` | Read campaign stats & outreach metrics |
| `getContactThread` | `GET /threads/{thread_id}` | Read outbound + inbound reply history |
| `listEmailAccounts` | `GET /users/me/email-accounts` | Check connected per-project sender mailboxes |

---

## Security Notes

- Always keep `Bearer` authentication enabled with your personal `pytch_live_...` token.
- Do not include raw `pytch_live_...` tokens inside Custom GPT Instructions or shared prompts.
- To revoke access at any time, go to **Profile → API & MCP → Regenerate Key** in Pytch.
