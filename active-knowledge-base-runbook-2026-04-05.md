# Active Knowledge Base Runbook

- **Version**: 2026-04-05
- **Purpose**: 让另一个 agent 看完后，能够直接搭建并运行一个可用的主动知识库系统
- **Audience**: agent / implementation partner / future self
- **Status**: Draft v1

---

## 1. Goal

This runbook describes how to implement and operate a markdown-first active knowledge base.

It is designed for a system where:
- raw sources are ingested over time
- an agent maintains durable knowledge pages
- memory is separated from reusable knowledge
- reports and delivery are explicit outputs
- completion is verified, not assumed

This document is implementation-oriented, not just conceptual.

---

## 2. Required top-level structure

Use a workspace with these top-level directories/files:

- `docs/` — architecture, workflows, idea files, runbooks
- `knowledge-base/` — durable knowledge artifacts
- `memory/` — daily logs and recent continuity
- `reports/` — user-facing report outputs
- `scripts/` — helper scripts for indexing, querying, generation
- `MEMORY.md` — long-term memory
- `AGENTS.md` — behavioral/control instructions for agents
- optional: `SOUL.md`, `USER.md`, project-specific control docs

Minimum required for a fresh implementation:

```text
workspace/
├── AGENTS.md
├── MEMORY.md
├── docs/
├── knowledge-base/
├── memory/
├── reports/
└── scripts/
```

---

## 3. Layer-to-path mapping

### Source layer
Recommended patterns:
- store source references inside knowledge pages, or
- keep raw captured materials in a dedicated location such as:
  - `sources/`
  - `inbox/`
  - or topic-specific raw folders

Rule:
- raw materials are treated as source-of-truth references
- agents may read them but should not silently rewrite them

### Knowledge layer
All durable, reusable knowledge goes under:
- `knowledge-base/...`

Recommended subfolders:
- `knowledge-base/learning/articles/`
- `knowledge-base/learning/videos/`
- `knowledge-base/learning/projects/`
- `knowledge-base/architecture/`
- `knowledge-base/references/`

### Memory layer
- `MEMORY.md` for stable long-term facts
- `memory/YYYY-MM-DD.md` for daily continuity

### Control layer
- `AGENTS.md`
- `docs/*.md`
- workflow docs
- scripts

### Delivery layer
- `reports/...`
- user-facing files copied or exported from docs/knowledge if needed

---

## 4. File naming conventions

Use date-prefixed, slugged markdown files when practical.

### Articles
```text
YYYY-MM-DD-topic-summary.md
YYYY-MM-DD-author-topic-summary.md
```
Example:
```text
2026-04-05-carl-hendrick-ai-brain-fry-workslop-summary.md
```

### Videos
```text
YYYY-MM-DD-video-title-summary.md
```
Example:
```text
2026-04-03-andrej-karpathy-dwarkesh-summoning-ghosts-summary.md
```

### Project references
```text
YYYY-MM-DD-project-or-idea-reference.md
```
Example:
```text
2026-04-05-karpathy-llm-wiki-gist-reference.md
```

### Reports
```text
YYYY-MM-DD-report-topic.md
report-topic-YYYY-MM-DD.md
```
Choose one style and stay consistent.

### Daily memory
```text
memory/YYYY-MM-DD.md
```

Rule:
- do not invent inconsistent file names per session
- prefer deterministic names
- include date when the artifact reflects a specific day’s interpretation

---

## 5. Decision rules: memory vs knowledge vs report

### Write to `memory/YYYY-MM-DD.md` when:
- the user shared a day-specific fact
- a day-specific decision was made
- health/workout/status data was provided
- a correction or continuity note matters for later conversations

### Write to `MEMORY.md` when:
- the fact is long-term and likely reusable
- it is a stable preference, policy, or recurring rule
- it should survive beyond daily logs as a durable memory

### Write to `knowledge-base/...` when:
- the content is a reusable knowledge artifact
- it contains synthesis, summary, comparison, analysis, or reference value
- the user says save/archive/store in a knowledge sense

### Write to `reports/...` when:
- the output is primarily a deliverable for the user
- it is a generated report, briefing, export, or handoff artifact

Important:
- one task may touch all three layers
- do not confuse daily continuity with reusable knowledge
- do not confuse stored knowledge with user delivery

---

## 6. Core operating workflows

## Workflow A — Ingest a new article/video/source

### Trigger
- user sends an article, video, PDF, transcript, gist, or asks to save/summarize/archive it

### Steps
1. access the source
2. extract/read the content
3. create a durable summary page under the correct `knowledge-base/...` path
4. include source metadata:
   - title
   - author
   - original link
   - date processed
   - notes on confidence if source was partial
5. if the source updates an existing topic, revise related pages
6. if the interaction created continuity facts or decisions, append to `memory/YYYY-MM-DD.md`
7. if user requested a deliverable, create a report or send the artifact
8. read back the modified files to verify
9. only then report completion

### Definition of done
- summary page exists
- source metadata is present
- relevant memory is updated if needed
- files were read back successfully
- user delivery completed if requested

---

## Workflow B — Answer a question with durable synthesis

### Trigger
- user asks a question that requires cross-source synthesis or produces a high-value answer

### Steps
1. if continuity matters, search memory first
2. search existing knowledge pages before re-deriving from scratch
3. synthesize the answer
4. if the answer has reuse value, save it as a knowledge page
5. if the answer is a deliverable, also write report/output form
6. verify file writes
7. deliver result if needed

### Definition of done
- answer is given
- if high-value, a durable page exists
- if promised, report or file is delivered
- verification has been performed

---

## Workflow C — Record daily continuity

### Trigger
- user provides health data, workout data, plan changes, status changes, or day-specific decisions

### Steps
1. open `memory/YYYY-MM-DD.md` for the current day
2. create it if it does not exist
3. append only verified user-provided facts
4. do not invent missing values
5. read back the file

### Definition of done
- the daily memory file exists
- the new facts are present
- the content was read back

---

## Workflow D — Deliver a file to the user

### Trigger
- user says “send me the file” / “发给我” / wants attachment/downloadable file

### Steps
1. prepare the final file
2. ensure it is in an allowed send location if required by the runtime
3. send using the platform’s proper message-send flow
4. verify successful send response
5. only then claim it was sent

### Definition of done
- file exists
- platform send returned success
- no “done” message was sent before send confirmation

---

## 7. Verification rules

Before claiming completion, always verify with one of:
- file read-back
- command output
- delivery success receipt

Never rely on:
- “should be fine”
- “the code path looks correct”
- “it ought to work”

Accepted evidence examples:
- file contents read from disk
- successful CLI output
- message send confirmation

---

## 8. Indexing and maintenance

At minimum, maintain these patterns:

### Readable structure first
A human should be able to understand the system by reading:
- directory layout
- docs
- major knowledge pages

### Cross-reference maintenance
When useful:
- link related pages
- update overview/reference pages
- avoid isolated high-value pages

### Periodic maintenance tasks
- detect duplicate pages
- detect outdated claims
- detect pages worth merging
- detect missing overview/reference pages
- detect important results stranded in chat only

Optional but recommended:
- keep index files
- keep logs of ingest/query/report events
- maintain helper scripts for search and indexing

---

## 9. Minimum metadata for durable knowledge pages

Every durable page should ideally include:
- title
- source link or origin
- date created/processed
- summary or purpose line

Recommended optional fields:
- confidence note
- related project/topic
- comparison target
- last updated date

---

## 10. Anti-patterns

Do not:
- leave important conclusions only in chat
- say something is saved without writing it
- say something is sent without delivery confirmation
- mix daily memory and durable knowledge into one undifferentiated dump
- create vague filenames that cannot be rediscovered later
- treat every answer as ephemeral when it clearly has future value

---

## 11. Minimal examples

### Example 1 — Article summary
Input:
- user sends article URL and says summarize + save to knowledge base

Expected outputs:
- `knowledge-base/learning/articles/YYYY-MM-DD-topic-summary.md`
- `memory/YYYY-MM-DD.md` updated if there was a relevant decision or continuity note
- optional `reports/...` file if a deliverable was requested

### Example 2 — Video summary
Input:
- user sends video URL and asks for summary + archive

Expected outputs:
- transcript or extracted source if available
- `knowledge-base/learning/videos/YYYY-MM-DD-video-title-summary.md`
- report/delivery if requested

### Example 3 — Architecture note
Input:
- user and agent reach a durable system design decision

Expected outputs:
- `docs/...` or `knowledge-base/architecture/...`
- `memory/YYYY-MM-DD.md` updated with the decision note

### Example 4 — File delivery
Input:
- user says “send me the file”

Expected outputs:
- finalized file
- successful platform send receipt
- only then completion message

---

## 12. Implementation checklist for a new environment

A new agent/environment should be able to proceed in this order:

1. create top-level folders
2. create `AGENTS.md`
3. create `MEMORY.md`
4. create `docs/` with:
   - idea file
   - runbook
5. create `knowledge-base/` starter folders
6. create `memory/`
7. create `reports/`
8. create `scripts/`
9. define naming conventions
10. define ingest/query/deliver rules
11. test one real ingest
12. test one real delivery
13. verify read-back and confirmation flow

---

## 13. Final principle

The system should be understandable and operable by another competent agent without relying on hidden chat context.

If a future agent cannot continue the work from files alone, the system is still under-specified.

The runbook standard is therefore:

**files over context, verification over assumption, durable knowledge over disposable chat.**
