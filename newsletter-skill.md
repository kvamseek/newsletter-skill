# Skill: Weekly Newsletter Builder

## Purpose

Create and refresh a **leadership-level weekly HTML newsletter** for any program or workstream. The newsletter is Outlook-compatible (table-based HTML, inline CSS) and designed for copy-paste into Outlook.

## Trigger

When the user asks to "create a newsletter", "refresh the newsletter", "update the newsletter", "new newsletter edition", "weekly newsletter", or any variation involving creating or updating a weekly newsletter.

## Workflow

### Step 1: First-Time Setup (New Newsletter)

If no newsletter exists yet, gather the following from the user. Do NOT assume defaults — ask each one.

**Navigation:** At any question, the user can say "go back" or "back to Q[N]" to revisit and change a previous answer. Track all answers in memory and re-present the previous question with their prior answer shown. After they update, resume from where they left off (do not re-ask questions that already have answers unless the change invalidates them).

1. **Newsletter name** — What is this newsletter about? (e.g., "Project Atlas Engineering Update", "Cloud Migration Weekly")
2. **Program/workstream names** — What are the key workstreams or tracks to cover? (e.g., "Backend Migration", "Security Hardening", "Testing & Validation")
3. **Team roster** — Who is on the team? Offer two approaches:
   - **Option A: Provide manually** — the user lists names and roles directly (e.g., "Alice Chen — Security Lead, Bob Smith — Launch PM")
   - **Option B: Infer from M365** — use Work IQ to search for the user's frequent collaborators on the program (based on recent meetings, emails, and chats). Present the discovered names and inferred roles, then let the user confirm, add, or remove people.
   The newsletter will be scoped to this team.
4. **Sections & Style** — What sections and visual style should the newsletter use? Offer three approaches:
   - **Option A: Use the default structure** — use the built-in section template (see default below)
   - **Option B: Reference an existing newsletter** — the user provides a URL to an existing Outlook newsletter, SharePoint page, or web page to use as a style/structure reference. Fetch the URL, extract the section structure, heading styles, badge formats, and layout patterns, then propose a section list based on what was found.
   - **Option C: Reference an email** — the user provides details about a reference email (subject line, sender, approximate date). Use Work IQ to find the email, extract its structure and formatting as a reference, then propose a section list based on what was found.

   **Default section structure** (used with Option A, or as fallback):
   - Header Banner (title, subtitle, week date)
   - Jump Nav (anchor links)
   - Background (static program context — what the program is, why it exists)
   - Executive Summary (status badges + key headlines)
   - Per-workstream updates (one section per workstream with status, progress, open items)
   - Timeline & Key Milestones (optional: embedded image + milestone table)
   - Risks & Issues (table with #, Type, Description, Owner, Mitigation)
   - Resources & Links
   - Footer (authors)

   After presenting the proposed sections (from any option), let the user add, remove, or reorder before confirming.

5. **Work item tracker** — Does the team use ADO, GitHub Issues, or another tracker? Offer options:
   - **ADO** / **GitHub Issues** / **Other** / **None (add later)**
   - If the user picks a tracker, collect the base URL pattern. They can either:
     - Provide the org/project names (e.g., "org: CEPlanning, project: Commerce and Ecosystems Planning")
     - **Paste a sample work item link** — extract the org, project, and URL pattern automatically
   - Key work items to track can be added now or later.
6. **Status badge scheme** — What statuses and colors to use? Offer this default:
   - RED: Critical / Off Track
   - AMBER: At Risk / Needs Attention
   - GREEN: On Track / Healthy
   - Or custom statuses the user prefers
7. **Output folder** — Where should newsletter files be saved? Offer a default based on the newsletter name: `[User's OneDrive]\[Newsletter_Name_snake_case]\` (e.g., `C:\Users\{user}\OneDrive - Microsoft\Project_Atlas_Update\`). The user can accept the default or provide a custom path. If the user skips or says "looks good" without providing a path, use the default.
8. **Data sources** — Where should the skill look for weekly updates?
   - User provides updates inline (default)
   - Search email/Teams via Work IQ for status updates from team
   - Reference documents (SharePoint decks, status reports)
   - Combination of the above
9. **Timeline image** — Does the user have a Gantt chart or timeline image to embed? (optional)

After collecting all 9 answers, present a **Setup Summary** showing all choices in a compact table. Ask the user to confirm before creating any files. The user can say "change Q[N]" to revise any answer from the summary screen.

After confirmation, create:
- A **context file** (`NEWSLETTER_CONTEXT.md`) in the output folder with all program details, team roster, work items, and formatting rules
- A **template HTML file** (`[Newsletter_Name]_Template_outlook.html`) as the master template
- A **first edition** dated HTML file

### Step 2: Refresh an Existing Newsletter

If a newsletter already exists (context file found in the output folder):

1. **Read the context file** — Load `NEWSLETTER_CONTEXT.md` for program details, team roster, work items, and formatting rules
2. **Ask for the week date** — What week is this edition for?
3. **Ask for updates** — What changed this week? Prompt for:
   - Per-workstream status changes
   - Work item state changes (new, completed, blocked)
   - Milestone updates
   - Risk changes (new, resolved, severity changes)
   - Key headlines for exec summary
4. **Optionally search M365** — If the user wants, use Work IQ to find status emails, meeting notes, and chat threads from the team for the past week

### Step 3: Create the New Edition

1. **Find the latest edition** — Look for the most recent `_outlook.html` file in the output folder. If none exists, use the template.
2. **Copy to new file** — Create `[Newsletter_Name]_[MonthAbbr_DD_YYYY]_outlook.html`
3. **Never overwrite prior editions** — Each week gets its own file for audit trail.

### Step 4: Apply Updates

Use the `edit` tool for surgical changes to the new file. Do NOT regenerate the full file. Apply in this order:

1. **Date** — Update header banner, `<title>`, and subtitle
2. **Executive Summary** — Update status badges and key headlines
3. **Workstream sections** — Update each workstream's status, progress, open items, and work item tables
4. **Timeline & Milestones** — Update milestone statuses (only if user specifies changes)
5. **Risks & Issues** — Add/remove/update risk items as specified
6. **Resources** — Update links if needed

### Step 5: Deliver and Review

1. **Open the HTML in browser** for preview
2. **Present a change summary** in table format:

   | Section | Changes |
   |---------|---------|
   | Date | Updated to Week of [date] |
   | Exec Summary | [what changed] |
   | [Workstream] | [what changed] |
   | Risks | [what changed] |

3. **Remind the user** of the copy-paste workflow: Open in browser → Ctrl+A → Ctrl+C → Paste into new Outlook email

### Step 6: Iterate

Be ready to refine based on user feedback. Common requests:
- Adjust wording or tone
- Add/remove work items or sections
- Change status levels
- Restructure sections
- Remove outdated content

## Outlook HTML Formatting Rules

These rules are **critical** — Outlook uses Word's HTML engine which strips modern CSS.

- **Table-based layout only** — no divs for structure, no flexbox/grid, no CSS classes
- **All styles inline** — every element gets its own `style=""` attribute
- Container width: **960px**
- Font: `'Segoe UI',Calibri,Helvetica,Arial,sans-serif`
- Status badge colors (inline `<span>` with `display:inline-block; padding:2px 10px; border-radius:3px; font-size:11px; font-weight:700`):
  - RED: `background-color:#d13438; color:#ffffff`
  - AMBER: `background-color:#ffaa44; color:#323130`
  - GREEN: `background-color:#107c10; color:#ffffff`
- Table headers: `background-color:#0078D4; color:#ffffff; padding:8px 10px; font-size:12px; border:1px solid #005a9e`
- Table cells: `padding:8px 10px; border-bottom:1px solid #e1dfdd; font-size:13px; color:#323130`
- Alternating rows: even rows get `background-color:#faf9f8`
- Callout boxes: table with left border cell (4px wide, colored) + content cell
  - Info: border `#0078D4`, bg `#f3f2f1`
  - Warning: border `#ffaa44`, bg `#fff4ce`
  - Critical: border `#d13438`, bg `#fde7e9`
- Links: `color:#0078D4` always inline
- Section headings: `font-size:18px; font-weight:600; color:#0078D4; border-bottom:2px solid #0078D4`
- Sub-headings: `font-size:15px; font-weight:600; color:#323130`
- Images: base64-embedded, `width="900"`, keep as-is unless user provides a new image
- Use `role="presentation"` on all layout tables
- MSO-specific: include `<!--[if gte mso 9]>` XML block for PixelsPerInch, `mso-table-lspace:0pt`, `mso-table-rspace:0pt`

## Context File Structure

When creating `NEWSLETTER_CONTEXT.md`, use this structure:

```markdown
# [Newsletter Name] — Context for Copilot CLI

## What This Is
[One-line description of the newsletter and its audience]

## Program
[Brief program description — what it is, why it exists, key dates]

## Team (newsletter scoped to these people only)
| Name | Role |
|------|------|
| [Name] | [Role/Area] |

## Files — All at `[output folder path]`
| File | Purpose |
|------|---------|
| `[Name]_Template_outlook.html` | Master template / fallback |
| `[Name]_[DATE]_outlook.html` | Per-week editions for traceability |
| `NEWSLETTER_CONTEXT.md` | This context file |

## Weekly Workflow
1. Copy latest edition → new dated file
2. Update date in header and title
3. Apply user's updates
4. Open in browser for preview
5. Never delete prior editions

## Newsletter Sections
[List all sections with brief description of each]

## Work Item References
Base URL: `[tracker URL pattern]`

### [Workstream 1] Items
| ID | Title | Owner | Status |
|----|-------|-------|--------|

### [Workstream 2] Items
| ID | Title | Owner | Status |
|----|-------|-------|--------|

## Key Milestones
| Milestone | Target | Current Status |
|-----------|--------|---------------|

## Risks & Issues
| # | Type | Description | Owner | Mitigation |
|---|------|-------------|-------|------------|

## Instructions for Copilot
- The Outlook HTML file is the source of truth — always edit that (or a copy of it)
- Use `edit` tool for surgical changes; do NOT regenerate the full file
- Keep content scoped to the team roster only
- Each week MUST create a new dated file — never overwrite prior weeks
- After creating the file, always open it in the browser for preview
```

## Key Rules

- The **Outlook HTML file** is the source of truth — always edit that (or a copy)
- Use the `edit` tool for surgical changes; do NOT regenerate the full file (~500KB+ with embedded images)
- Keep content scoped to the **team roster** defined in the context file
- Each week **MUST** create a new dated file — never overwrite prior editions
- After creating/updating, always open in browser for preview
- The copy-paste workflow is: browser → Ctrl+A → Ctrl+C → paste into new Outlook email
- When searching for updates via Work IQ, focus on the team members listed in the roster
- Always read the context file at the start of each session before making changes

## Notes

- This skill supports any program, workstream, or team — not tied to a specific project
- The first-time setup creates all scaffolding; subsequent runs just refresh with new updates
- The context file (`NEWSLETTER_CONTEXT.md`) is the persistent memory across sessions — keep it updated when the user adds new work items, team members, or sections
- Formatting rules are optimized for Outlook (Word HTML engine) and tested with both Classic and New Outlook
