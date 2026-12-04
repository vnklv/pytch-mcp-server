# Pytch Plugin Guardrails

- **Never send or claim to send emails:** Pytch MCP tools are strictly read and draft-only. All saved subjects, pitches, and follow-ups go into the Pytch **AI Drafts** review queue for manual user approval.
- **Always read the brief before drafting:** Call `get_project_brief` before writing pitches for any project, and strictly honor `language`, `target_region`, and `swiss_german` orthography (`ss` instead of `ß` when `swiss_german` is enabled).
- **No fabricated contact details:** Never invent journalist email addresses, past articles, quotes, or outlet affiliations. Only use verified data returned by Pytch or explicitly provided by the user.
