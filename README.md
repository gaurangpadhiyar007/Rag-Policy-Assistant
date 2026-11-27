# RAG Policy Assistant: Cited Answers from Company Policies

**A retrieval-augmented generation (RAG) system over a company's own policy documents, with the controls HR, IT and leadership need to run it.**

Employees ask in plain language ("How many leave days can I carry forward?"). The system retrieves the relevant passages from the official, currently published policies for their region, and Claude writes an answer grounded only in those passages, with links to the exact source. Policy owners upload, test and publish documents; admins see what people ask, where the policies have gaps, and what it costs.

## How it works

![RAG Policy Assistant architecture](architecture.svg)

In short:

```
Policies (PDF, DOCX, DOC, Markdown, scanned PDFs)
  → section-aware chunking → embeddings → index
Question
  → follow-up rewritten as a standalone question
  → hybrid retrieval: semantic (embeddings) + keyword (BM25), merged with Reciprocal Rank Fusion
  → filtered to policies that are published, in effect today and apply to the asker's region
  → verified answer or answer cache hit? → instant answer, no LLM call
  → otherwise Claude answers from the retrieved passages only, with citations
  → no supporting passage? → says so and offers escalation instead of guessing
```

> **Note:** this repository is a public showcase of the features and screenshots only. The source code is in a private repository.
>
> All screenshots come from a demo instance with a fictional company ("Northwind"), fictional people and sample policies. No real data is shown.

![Chat with cited answer](screenshots/04-answer-with-citations.png)

---

## Highlights

- **Grounded, cited answers.** Every answer is generated only from passages retrieved from your PDF, DOCX, DOC and Markdown policies, and cites them. If the retrieved passages don't cover a question, the system says so instead of guessing.
- **Hybrid retrieval.** Semantic search (embeddings) plus keyword search (BM25), merged with Reciprocal Rank Fusion, so it catches both paraphrases and exact terms like "EL" or "Section 4.2".
- **Right policy for the right person.** Answers use only policies that are published, in effect today, and apply to the asker's region (e.g. India vs US vs UK).
- **Draft → test → publish workflow** with version history, AI-generated "what changed" summaries, and acknowledgement tracking.
- **Gets better over time.** Verified answers, an answer cache, a gap report of unanswered topics, and escalation to the department that owns the policy.
- **Built for companies.** Hierarchical roles and permissions, per-department policy ownership, an audit log, two-step sign-in, session management, rate limits and per-role AI usage limits.

---

## For employees

### Ask in your own words
A chat interface on top of the RAG pipeline, with suggested questions (the ones HR has verified), saved conversations and follow-up questions that keep context.

![Chat welcome screen](screenshots/02-chat-welcome.png)

### Trustworthy answers with sources
Answers are formatted (lists, tables, bold), marked **Verified** when HR has approved the official answer, and end with links to the policies they came from. Clicking a source opens the policy at the right page or section.

![Verified answer with sources](screenshots/03-verified-answer-with-sources.png)

### When the policies don't have the answer
The assistant says it couldn't find it rather than inventing an answer, and highlights **Ask HR**. The question, the assistant's reply and an optional note go to the department that owns the relevant policy; their reply shows up in the chat.

| Unanswered question | Ask HR |
|---|---|
| ![Possibly unanswered question](screenshots/05-unanswered-question.png) | ![Ask HR dialog](screenshots/06-ask-hr.png) |

### Your questions, saved chats and acknowledgements
- Every conversation is saved and searchable, across browsers and devices.
- *Your questions* lists everything you've asked, with any department replies.
- Policies that must be acknowledged show a banner until you've read them and confirmed.
- A usage meter shows your AI allowance, with a one-click request for more.

![Your questions](screenshots/07-your-questions.png)

---

## For policy owners (HR, Finance, IT…)

### Citations for reviewers
People with the citations permission see `[n]` markers linked to the exact excerpts, with match scores, plus switches to **test draft policies** or **include expired policies** in the chat.

![Answer with citations](screenshots/04-answer-with-citations.png)

### Policy library
Upload up to 10 files at a time (indexed in the background). Each policy has a category, region, effective and expiry dates, a version number, a draft/active/scheduled/expired status and acknowledgement progress. Departments own and manage their own policies.

![Policies](screenshots/09-policies.png)

### Publish with "what changed"
Uploading a file with the same name creates a new draft version. The published version keeps answering until the new one is published, so answers never mix old and new rules. Claude compares the two versions and summarises the material changes; everyone affected sees a "Policies updated" notice after publishing, and can be asked to acknowledge it again.

![Publish dialog with what changed](screenshots/10-publish-what-changed.png)

### More for policy owners
- **Preview and download** the original (PDF viewer, formatted DOCX, rendered Markdown).
- **Scanned PDFs** are read by Claude page by page, so image-only documents can be searched too.
- **Test questions:** keep a set of questions with expected answers and run them against drafts before publishing. Claude checks each answer.

![Policy preview](screenshots/11-policy-preview.png)

---

## For admins and department heads

### Dashboard
Questions asked, the share answered, the share rated helpful, instant (cached) answers, AI token usage, most-used policies, the heaviest users and a *Needs attention* list. Department heads see the same for their own team.

![Admin dashboard](screenshots/08-admin-dashboard.png)

### Department inbox
Questions escalated by employees, routed to the department that owns the policy. Reply in place, and optionally save the reply as the verified answer for the next person who asks.

![Department inbox](screenshots/12-department-inbox.png)

### Question log and gap report
Every question with its answer, sources, rating and status (filter, search, export CSV). Who asked is shown only to roles allowed to see it. The **gap report** groups unanswered and 👎-rated questions by meaning, and Claude names the topics, so policy teams see what's missing.

| Question log | Gap report |
|---|---|
| ![Question log](screenshots/13-question-log.png) | ![Gap report](screenshots/14-gap-report.png) |

### Verified answers and answer cache
- **Verified answers:** the official answer to common questions, given instantly with no AI call. They're flagged for review automatically when an underlying policy changes, and can be shown as suggested questions.
- **Answer cache:** repeated questions are answered instantly. Reuse is strict (same visible policies, same retrieved passages, no differing key term such as "maternity" vs "paternity"), and an answer is dropped when its policy changes or people rate it unhelpful.

| Verified answers | Answer cache |
|---|---|
| ![Verified answers](screenshots/15-verified-answers.png) | ![Answer cache](screenshots/16-answer-cache.png) |

### Users, roles and permissions
- Roles form a tree under the Company Admin, with departments (HR, Tech, Finance, COE…) and their sub-roles.
- A sub-role can only have permissions its parent has.
- Department heads manage the people and roles below them.
- 16 fine-grained permissions cover viewing, managing, testing and publishing policies, seeing who asked, managing the cache, verifying answers, answering escalations, tracking acknowledgements and more.

| Users | Roles and permissions |
|---|---|
| ![Users](screenshots/17-users.png) | ![Roles and permissions](screenshots/18-roles-permissions.png) |

### AI usage limits and audit log
- **Usage:** every role has an AI token allowance per rolling 24 hours, with personal overrides. People can request more and admins approve or decline. Upload limits can be set from the UI.
- **Activity:** an audit trail of sign-ins, policy, user, role and cache changes, questions and CSV exports, filterable by person and type.

| Usage limits | Activity log |
|---|---|
| ![Usage limits](screenshots/19-usage-limits.png) | ![Activity log](screenshots/20-activity-log.png) |

---

## Security and privacy

- Two-step sign-in with authenticator apps and recovery codes, which can be required for admins or everyone
- Session list with "sign out everywhere", plus idle and absolute session timeouts
- Strong password rules; passwords set by an admin are temporary and must be changed at next sign-in
- Rate limits on questions and API requests
- Who-asked visibility controlled by permission; question-log retention period configurable
- Sanitised rendering of answers and previews; automatic daily database backups

![Security settings](screenshots/21-security.png)

---

## Built with

- **RAG pipeline:** section-aware chunking · Voyage AI embeddings (hosted API or a local model with no key needed) · hybrid semantic + BM25 retrieval with Reciprocal Rank Fusion · strict similarity-based answer cache
- **LLM:** Claude (Anthropic) for grounded answers, follow-up rewriting, version change summaries, OCR of scanned PDFs and gap-report topic naming
- **App:** Node.js · Express · SQLite · vanilla HTML/CSS/JS front end · PM2

---

*Source code is private. For a demo or to discuss the project, please get in touch.*

© 2026 Gaurang Padhiyar. All rights reserved. See [LICENSE](LICENSE).
