# Active Knowledge Base Idea File

- **Version**: 2026-04-05
- **Purpose**: 极简、agent-friendly、可快速实例化的主动知识库说明书
- **Audience**: LLM agent / 新机器 / 新环境 / 协作者
- **Status**: Draft v1

---

## 1. Core idea

This system is **not** a chat history, and it is **not** a plain RAG folder.

It is a **persistent, compounding knowledge system** built on markdown files.

The core pattern is:
- Raw materials come in
- The agent reads, summarizes, restructures, cross-links, and files them
- High-value answers are written back into the knowledge base
- Memory, reports, and delivery are handled as separate but connected layers

The goal is to make knowledge **accumulate**, not be rediscovered from scratch on every query.

---

## 2. Layer model

This system has five layers.

### Layer 1 — Raw / Source Layer
Immutable or near-immutable source materials.
Examples:
- articles
- papers
- transcripts
- screenshots
- notes captured from outside

Rule:
- sources are the source of truth
- agents read from them, but do not treat chat context alone as durable knowledge

### Layer 2 — Knowledge Layer
Structured markdown knowledge base.
Examples:
- topic summaries
- video summaries
- article analyses
- project references
- architecture notes
- deployment guides

Rule:
- knowledge pages are persistent artifacts
- they should be updated, linked, and reused
- good answers should be written back here instead of dying in chat

### Layer 3 — Memory Layer
Personal continuity and daily state.
Examples:
- `MEMORY.md`
- `memory/YYYY-MM-DD.md`

Rule:
- daily facts go to daily memory
- long-term stable facts or recurring preferences go to long-term memory
- important decisions should not remain only in conversation

### Layer 4 — Control Layer
Documents and scripts that tell the agent how to behave.
Examples:
- `AGENTS.md`
- workflow docs
- indexing/query scripts
- control-layer docs

Rule:
- the agent is not a generic chatbot
- it is a constrained knowledge maintainer
- structure, workflows, validation, and delivery rules live here

### Layer 5 — Delivery Layer
The final user-facing output layer.
Examples:
- reports
- attachments
- summaries sent to user

Rule:
- generated knowledge is not complete until it is either delivered or intentionally archived
- long-form deliverables default to file/attachment form when appropriate
- never report completion without verification

---

## 3. Primary operations

### Ingest
When a new source arrives:
1. read or extract it
2. summarize it
3. file it into the correct knowledge location
4. update related pages if needed
5. record important facts/decisions into memory if relevant
6. verify file writes

### Query
When the user asks a question:
1. search existing memory/knowledge first if continuity matters
2. synthesize from existing pages when possible
3. if a high-value answer is produced, write it back into the knowledge base
4. deliver the result in the right format

### Lint / Maintain
Periodically or after meaningful changes:
1. check whether pages are outdated, duplicate, or misleading
2. check whether important conclusions only exist in chat and need externalization
3. check whether indexes / cross-references / overview docs need refresh
4. keep the system readable by humans, not just queryable by models

### Deliver
For user-facing outputs:
1. produce the final artifact
2. store it locally in the correct layer
3. deliver it to the user in the correct form
4. verify delivery or file existence before claiming completion

---

## 4. File roles

### Memory
- `MEMORY.md` = long-term stable memory
- `memory/YYYY-MM-DD.md` = daily log and recent continuity

### Knowledge base
- `knowledge-base/...` = durable knowledge artifacts
- use topic-appropriate folders
- prefer markdown pages with clear titles and dates when useful

### Reports
- `reports/...` = deliverable-oriented outputs
- may overlap with knowledge pages but are optimized for handoff/output

### Docs
- `docs/...` = system design, architecture, workflows, deployment guides, idea files

---

## 5. Operating principles

### 1. Write, don’t just remember
If it matters, write it to the appropriate layer.

### 2. Good answers should compound
If an answer required real synthesis, it likely deserves a durable page.

### 3. Separate memory from knowledge
- personal continuity ≠ knowledge artifact
- daily state ≠ reusable reference page

### 4. Separate knowledge from delivery
A page stored locally is not the same as a result delivered to the user.

### 5. Verification before completion
Never say “done” until:
- file exists and was read back, or
- command output confirms success, or
- delivery success is confirmed

### 6. Prefer docs/specs/idea files upstream
In the agent era, the most reusable artifact is often:
- idea
- structure
- constraints
- workflow
not the exact implementation.

---

## 6. What this system is optimized for

This pattern is best for:
- long-running research
- personal knowledge accumulation
- recurring summaries
- article/video digestion
- project memory
- architecture and workflow documentation
- agent-assisted deep reading and synthesis

It is not optimized for:
- throwaway one-off chats
- purely ephemeral brainstorming with no reuse
- giant fully automated ingestion without review

---

## 7. Human vs agent roles

### Human
- chooses sources
- decides what matters
- asks the important questions
- judges whether synthesis is meaningful
- sets constraints and priorities

### Agent
- extracts
- summarizes
- cross-links
- files
- updates
- checks consistency
- prepares deliverables
- helps maintain system shape over time

The human provides direction.
The agent provides maintenance and structured execution.

---

## 8. Minimal workflow example

A new article arrives.

1. Save or access source
2. Read source
3. Create summary page in `knowledge-base/...`
4. If it affects existing project understanding, update related project/reference pages
5. Record key decision or continuity facts into memory
6. If user asked for output, create report or send artifact
7. Read back files to verify
8. Only then report completion

---

## 9. Design takeaway

This system treats markdown knowledge as a **living intermediate layer** between raw sources and final answers.

The key idea is simple:

**Don’t just retrieve knowledge. Build it, maintain it, and reuse it.**

And in the agent era, an important extension follows:

**The most reusable artifact is often not code, but a clear pattern document that another agent can instantiate.**
