---
name: pytch-outreach
description: >-
  Manage Pytch PR campaigns, inspect project briefs and journalist email
  threads, and draft personalized media pitches or follow-ups for human review.
  Use when the user asks to work with Pytch campaigns, journalists, outreach
  stats, or PR pitch drafts.
---

# Pytch PR Outreach Workflow

Follow this workflow whenever working with Pytch projects, contacts, or pitch drafts via the `pytch` MCP server.

## Step 1: Identify the Campaign

1. Call `list_projects` to see available PR campaigns, their `id`, `mode`, `status`, `language`, `target_region`, and `swiss_german` flag.
2. If the user did not specify a project and there are multiple active projects, present the list clearly and confirm which `project_id` to target.

## Step 2: Load the Project Brief First

1. Always call `get_project_brief(project_id)` before writing or editing any pitch.
2. Extract and strictly obey:
   - Brand positioning, key facts, and news hooks
   - Target region and language
   - Regional orthography rules (in particular, if `swiss_german` is `true`, always use `ss` instead of `ß` across all German subjects and pitches)

## Step 3: Inspect Contacts & Thread History

1. Call `list_project_contacts(project_id, status=..., limit=...)` to inspect contacts (`new`, `ai_drafts`, `sent`, `replied`, or `all`).
2. When preparing a follow-up or replying to a journalist, call `get_contact_thread(thread_id)` (accepts either `thread_id` or `result_id`) so the draft continues the exact conversation context.
3. Optionally call `get_project_statistics(project_id)` or `list_email_accounts()` when summarizing campaign health or checking mailbox assignment.

## Step 4: Draft & Save for Human Review

1. Write concise, editorially relevant pitches anchored to a real news hook and the journalist's beat/outlet. Do not use generic flattery or fabricated facts.
2. Save drafts without sending:
   - For an existing contact (`result_id`), call `save_contact_draft(result_id, subject=..., pitch=..., followup_pitch=..., notes=...)`.
   - For a newly sourced contact, call `add_project_contact(project_id, email, ...)` with optional `subject` and `pitch`.
3. Never state or imply that an email was sent. Always inform the user that the saved drafts are waiting in Pytch under **AI Drafts** for manual review and sending.
