# Weekly Newsletter Builder — Copilot CLI Skill

A reusable [Copilot CLI](https://github.com/github/copilot-cli) skill that creates and refreshes **Outlook-compatible weekly newsletters** for any program or workstream.

## What It Does

- Walks you through a guided setup (name, workstreams, team, style, tracker, etc.)
- Generates an Outlook-compatible HTML newsletter (table-based layout, inline CSS)
- Creates a context file (`NEWSLETTER_CONTEXT.md`) as persistent memory across sessions
- Each week, copies the latest edition → applies updates → opens in browser for copy-paste into Outlook
- Supports pulling updates from M365 (email, Teams, meetings) via Work IQ

## Setup

1. **Copy the skill file** into your Copilot skills folder:
   ```
   ~/.copilot/skills/newsletter.md
   ```

2. **Register it** by adding this to your `~/.copilot/copilot-instructions.md`:
   ```markdown
   ### Weekly Newsletter Builder
   When the user asks to "create a newsletter", "refresh the newsletter",
   "update the newsletter", "new newsletter edition", "weekly newsletter",
   or any variation involving creating or updating a weekly newsletter,
   follow the skill defined at `~/.copilot/skills/newsletter.md`.
   ```

3. **Use it** — just say:
   - *"create a newsletter"*
   - *"refresh the newsletter"*
   - *"new newsletter edition"*

## Features

- **Guided setup** with 9 questions (go back/revisit any time)
- **Style from reference** — point to an existing newsletter URL or email to clone the style
- **Team from M365** — auto-discover collaborators from recent meetings/emails
- **ADO / GitHub Issues** integration — paste a sample link to auto-extract URL patterns
- **Outlook-safe HTML** — table-based layout, inline CSS, MSO-specific fixes
- **Weekly audit trail** — each edition is a separate dated file, never overwritten
- **Context file** — `NEWSLETTER_CONTEXT.md` persists all settings across sessions

## Trigger Phrases

`create a newsletter` · `refresh the newsletter` · `update the newsletter` · `new newsletter edition` · `weekly newsletter`
