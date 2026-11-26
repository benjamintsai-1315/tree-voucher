---
name: asana-scrum-ticket
description: Create or update Asana scrum tickets from product discussions, requests, bug reports, specs, or implementation needs. Use when the user asks to record work in Asana, including during PO interviews. Main tickets use Context, User Story, and To-do; automatic child tickets are limited to the involved BE, FE, and QA functions.
---

# Asana Scrum Ticket

Use this skill to turn confirmed product context into concise, trackable Asana work without prematurely deciding each function's implementation breakdown.

## Default Destination

- Project: `小樹生活` (`1210194710906502`)
- Backlog: `1210260582779961`
- Specs Needed: `1218536301561128`
- Ready to Go: `1210194710906507`
- Default assignee: `Benjamin Tsai` (`1210041632958364`)

Use another destination or assignee only when the user explicitly specifies one or an existing matching task already belongs elsewhere.

## Creation Intent

- When the user explicitly asks to create, record, open, or update an Asana ticket, perform the write directly.
- During a PO interview, phrases such as「開單記錄」「記到 Asana」「幫我開單」are sufficient authorization to create or update the ticket.
- If the user is only brainstorming or asking for wording, draft without writing.

## Before Writing

1. Search existing tasks by the feature name, relevant nouns, and known parent task before creating anything.
2. Update the closest matching task when it represents the same work. Do not create a duplicate merely because the wording differs.
3. Preserve the interview or discussion source in `Context`, including a source link when one is available.
4. Preserve unresolved questions in `To-do` as clearly labeled confirmation items.
5. Do not invent a due date. Leave it unset when the user provides no date.

## Main Ticket

Use exactly this section order:

```markdown
# Context
- 說明需求來源、背景、動機，以及為什麼現在要做。

# User Story
我是 {角色}，我想要做 {目標}，所以需要 {能力或改動}

# To-do
- [ ] 列出要完成的工作
- [ ] 待確認：列出尚未釐清但不阻礙記錄需求的問題
- [ ] 細部規格請參考 SPEC：{文件或連結}
```

Rules:

- `Context` explains motivation and relevant product context, not implementation detail.
- Use the User Story format `我是 OOO，我想要做 XXX，所以需要 ZZZ` when it clarifies user value. For a purely technical task, write `不適用（純技術任務）`.
- `To-do` states what must be done. Keep detailed behavior in a referenced SPEC instead of duplicating it.
- Keep the title specific and easy to scan. Prefer `{模組}｜{要完成的事}` or `{動詞}{目標}`.

## Section Selection

- Default to `Backlog`.
- When the user explicitly says the work should be scheduled but the purpose, scope, or major execution blockers are still unresolved, use `Specs Needed`.
- When the PO interview has clarified the purpose, functional scope, and major questions that would block execution, complete the ticket and use `Ready to Go`.
- Existing clarified state wins. Never move development, QA, or completed work backward to `Backlog` or `Specs Needed` merely because this workflow is being applied later.

## Functional Child Tickets

After creating or updating the main ticket, create child tickets only for functions genuinely involved in the confirmed scope:

- `BE｜{主題}` for backend, data, API, batch, integration, or server-side work.
- `FE｜{主題}` for client UI or frontend work.
- `QA｜{主題}` for verification work when QA involvement is part of the confirmed scope.

Each functional child ticket must:

- reference the main ticket by task name and URL or task ID;
- summarize only the confirmed scope owned by that function;
- keep unresolved cross-functional questions visible;
- avoid defining that function's implementation plan on its behalf.

Do not automatically create children per API, endpoint, screen, implementation step, SPEC, QA test case, manual test, or automated test. After alignment, the corresponding BE, FE, or QA owner defines their own detailed subtasks and checklist. An explicit user instruction to use another breakdown always takes priority.

## Verification

After writing, read the resulting task and verify:

- correct project and section;
- correct assignee;
- main description contains `Context`, `User Story`, and `To-do` in order;
- source and unresolved questions are retained;
- no due date was guessed;
- functional children match only the involved BE, FE, and QA scope;
- no duplicate task was created.

Report the main task link, created or updated functional child links, and any remaining open questions.
