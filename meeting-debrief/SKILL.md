---
name: meeting-debrief
description: Post-meeting debrief that turns a transcript or your notes into an update of a per-client wiki page in your repo. Combines the facts from the meeting with 3 targeted questions to you, so the wiki captures interpretation, not just facts. Use after any client or stakeholder meeting, or when the user says "debrief", "process this meeting", or "update the wiki after the meeting".
---

# Meeting Debrief

Process a meeting into a knowledge base update. Your agent maintains a `wiki/` folder of markdown files in your repo — one page per client — and this skill keeps it current: it extracts facts from a transcript or your notes, asks you 3 targeted questions to capture what a transcript never contains (relationship shifts, promises, gut feeling), and writes the combined result into the client's wiki page.

## When to Use This Skill

Activate when the user says:
- `/debrief` or `/debrief [client name]`
- "debrief this meeting"
- "process this meeting"
- "update the wiki after the meeting"

## Input

The meeting content comes from the user, in one of two forms:

1. **A transcript** — pasted into the chat, or a file path to a transcript file (from any recording/transcription tool).
2. **The user's own notes** — pasted or as a file path.

If the user invoked the skill without providing either, ask for it: "Paste the transcript or your notes, or give me a file path."

## Wiki Initialization

On first use, create the wiki directory structure if it does not exist:

```bash
WIKI_DIR="$(git rev-parse --show-toplevel 2>/dev/null || pwd)/wiki"
if [ ! -d "$WIKI_DIR" ]; then
  mkdir -p "$WIKI_DIR/clients" "$WIKI_DIR/sources"
  echo "Wiki directory created: $WIKI_DIR"
  echo "INIT_NEEDED=true"
else
  echo "INIT_NEEDED=false"
fi
```

If `INIT_NEEDED=true`: write the initialization files (schema, index, log) from the templates below, then continue with the debrief.

### wiki/schema.md (write on init)

```markdown
# Wiki — Schema

This file defines the conventions for all wiki pages. ALWAYS read this before writing or modifying a wiki page.

## Principles

1. **Narrative, not data.** Client pages read like a case officer briefing, not a CRM record.
2. **Every claim has a source.** No unattributed statements. Link to sources/.
3. **Standard markdown links.** No [[wiki-links]]. Use `[text](../path/to/file.md)`.
4. **Frontmatter is mandatory.** Every page has YAML frontmatter.
5. **One language.** Write all wiki content in the team's working language and keep it consistent.

## Client Page Template

Filename: `clients/{company-name-slug}.md`

---
client: "{Company Name}"
slug: "{company-name-slug}"
sector: "{sector}"
contact_persons:
  - name: "{Name}"
    role: "{Role}"
created: "YYYY-MM-DD"
last_updated: "YYYY-MM-DD"
meeting_count: 0
source_count: 0
tags: []
---

### Sections (in this order):

1. **Relationship Summary** — Evolving narrative: who they are, what they want to achieve, where they stand, how the relationship is developing.
2. **Key Agreements & Promises** — Table: Date | Agreement | Status | Source
3. **Project Status & Deliverables** — What we deliver, where we stand, results.
4. **Open Questions & Risks** — Unanswered questions, risks, points of attention.
5. **Meeting History** — Table: Date | Type | Key Takeaways | Source (link to sources/)
6. **Next Meeting Prep** — Auto-generated suggestions based on open questions and agreements.

## Source Page Template

Filename: `sources/{YYYY-MM-DD}-{client-slug}-{type}.md`
Types: meeting, presentation, article, proposal, workshop

---
source_type: "meeting"
client: "{Company Name}"
date: "YYYY-MM-DD"
participants: []
---

### Sections:
1. **Summary** — 3-5 sentences.
2. **Key Decisions** — What was decided.
3. **Action Items** — Who does what, by when.
4. **Insights** — What stood out, what was left unsaid.

## Index Convention

`index.md` lists all wiki pages:

- **Clients:** One line per client: `- [{Company Name}](clients/{slug}.md) — {sector}, {meeting_count} meetings`
- **Sources:** One line per source: `- [{date} {client} {type}](sources/{filename}.md)`

## Log Convention

`log.md` is append-only. Each entry:

## [YYYY-MM-DD] {type} | {title}
{Short description of what was processed}
Pages updated: {list}
```

### wiki/index.md (write on init)

```markdown
# Wiki — Index

Last updated: {today}

## Clients

_No client pages yet. Run `/debrief [client name]` to start._

## Sources

_No sources processed yet._
```

### wiki/log.md (write on init)

```markdown
# Wiki — Log

Chronological record of all wiki activity.

## [{today}] init | Wiki initialized
Wiki created. Schema, index, and log files written.
```

---

## Debrief Workflow

### Step 1: Identify the Client

If the user ran `/debrief [name]`, use that name.
If just `/debrief`: ask "Which client is this debrief for?"

### Step 2: Read the Wiki Schema

Read `wiki/schema.md` and use its templates and conventions for all writes.

### Step 3: Get the Meeting Content

Ask the user for the transcript or their notes (pasted or a file path) if not already provided. If a file path was given, read the file.

Confirm the basics before processing: "This is the meeting with {client} on {date}, correct?" Determine the meeting date from the content or ask.

### Step 4: Extract Facts

Read the full transcript or notes. Extract:
- **Key decisions:** What was decided?
- **Action items:** Who does what, by when?
- **Client pain points:** What are they struggling with?
- **Project status:** Where do things stand?
- **Relationship signals:** Enthusiasm, doubt, urgency?

### Step 5: Read the Existing Wiki Page

Check whether `wiki/clients/{client-slug}.md` exists.
- **Exists:** Read the page. Note earlier agreements, open questions, meeting count.
- **Doesn't exist:** Create a new page from the template in schema.md. Fill in the frontmatter (client name, slug, sector if known, date).

For the slug: lowercase, spaces become hyphens. "Van der Berg Logistics" becomes "van-der-berg-logistics".

### Step 6: Ask the User 3 Questions (individually)

This is the core of the skill: a transcript captures what was said, but not what you noticed. Ask these questions **one at a time**, and wait for each answer before asking the next. Offer "nothing notable" and "skip" as valid answers.

**Question 1:**
> "What changed in the relationship or the project since last time?"

**Question 2:**
> "Which concrete agreements or promises were made in this meeting?"

**Question 3:**
> "What's your gut feeling? What is the client not saying out loud, but you can sense?"

### Step 7: Write the Wiki Update

Combine transcript extraction + the user's answers + the existing page:

1. **Update the client page** (`wiki/clients/{slug}.md`):
   - Relationship Summary: add new context (append, don't overwrite)
   - Key Agreements: add new agreements to the table
   - Project Status: update with new information
   - Open Questions: add new questions, mark answered ones as resolved
   - Meeting History: add a new entry with a link to the source page
   - Next Meeting Prep: regenerate based on open items
   - Frontmatter: increment meeting_count, update last_updated

2. **Write the source page** (`wiki/sources/{date}-{slug}-meeting.md`):
   - Follow the source template from schema.md
   - Summary, decisions, action items, insights

3. **Update the index** (`wiki/index.md`):
   - Add the client if new, or update the meeting count
   - Add the source entry

4. **Update the log** (`wiki/log.md`):
   - Append entry: `## [{date}] debrief | {client name}`
   - List the pages updated

### Step 8: Commit

If the wiki lives in a git repository, commit the changes:

```bash
git add wiki/
git commit -m "wiki: debrief {client-slug} — {date}"
```

Note: client wikis often contain confidential information. If this repo is shared or public, flag that to the user before committing and suggest keeping the wiki in a private repo instead.

### Step 9: Confirmation

Show a summary:

```
DEBRIEF PROCESSED: {client name}
  Client page: wiki/clients/{slug}.md (updated)
  Source: wiki/sources/{date}-{slug}-meeting.md (new)
  New agreements: {count}
  Open questions: {count}
```

## Bootstrapping Mode

To seed a client that has history but no wiki page yet:

```
/debrief [client name] --bootstrap
```

In bootstrap mode:
1. Ask the user for multiple past transcripts or notes (paste or file paths) covering the relationship so far
2. Generate a richer initial client page from all of them combined
3. Ask the same 3 questions, but about the whole relationship rather than the last meeting

## Quality Rules

- **Never invent information.** If it's not in the transcript, notes, or answers, don't write it down.
- **Always attribute.** Every claim on the client page links to a source.
- **Append, don't overwrite.** The Relationship Summary grows; it is not rewritten each time.
- **Keep frontmatter accurate.** Always update meeting_count, source_count, last_updated.
