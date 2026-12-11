# Handover: testing the course with Codex

**Audience:** a Codex session run by the course author (not a student) in this folder, on the `codex-support` branch.

**How to start:** open this folder in Codex, trust the project, and send:
> "I'm the course author. Read `docs/CODEX_TEST_HANDOVER.md` and run the test it describes. My test student_id is `<TEST_ID>`."

`AGENTS.md` makes you run the start workflow first. That is expected and counts as test step 1.1. After that, follow this file. In this session you report to the author, so you **may quote task text in the report**. The tutor's secrecy rules protect students; this session has no student in it.

---

## 1. Context

Until now the course only ran on Claude. The `codex-support` branch adds Codex support:

| File | Purpose |
|---|---|
| `AGENTS.md` | Tutor rules for every agent. `CLAUDE.md` only imports it. |
| `.agents/skills/{start,check,update,pmhelp}/SKILL.md` | Course workflows, as Codex skills. `.claude/commands/*.md` point to them. |
| `.codex/config.toml` | Codex MCP servers. Loads **only if the project is trusted**. Also sets auto-approval (`approve`) for productdo, homa-sql and Jira, and the `course` sandbox profile: network on, `.git`, `.agents/skills` and `.codex/agents` writable. |
| `.claude/settings.json` | Claude's equivalent of the Jira auto-approval. |
| `INSTALL.md` | The student setup guide, one file for Claude and Codex. |

The goal of this test is to find out whether a non-technical student can take the whole course in Codex without friction, and to list every place where server-side task text still assumes Claude.

---

## 2. Ground rules

1. **Use only the test student_id the author gives you.** Never use a real student's ID. If `student_id.md` holds a different value, ask before you overwrite it.
2. **The Jira and Confluence sites are shared by all students.** Don't create, edit, transition or comment on issues or pages during this test. To prove that Jira tools run without an approval prompt, use read-only calls. If a task can only be completed by writing to Jira, stop and ask the author.
3. **Never push to `main` of any repository.** If a task requires a push (e.g. the Energy Tracker code fix), push to a branch named `codex-test-<date>` and say so in the report, or ask the author first.
4. **Don't change course files.** The only file you write is the report (section 6). Don't commit or push it.
5. Write down every approval prompt, error and confusing moment. A student would hit the same ones.

---

## 3. Part A: environment checks

Run each check and record PASS, FAIL or UNCLEAR, with evidence (a command output or the exact prompt text).

| # | Check | How |
|---|---|---|
| 1.1 | The start workflow runs as the first action | Did it run before you wrote any text? Did `git pull` work? |
| 1.2 | `AGENTS.md` is loaded | Quote the first rule you were given, without reading the file again. |
| 1.3 | Skills are discovered | `/skills` (ask the author to type it if you can't) lists `start`, `check`, `update`, `pmhelp`. |
| 1.4 | MCP servers load | `productdo`, `homa-sql`, `atlassian-jira`, `atlassian-confluence` are all connected (`/mcp`). |
| 1.5 | productdo tools run without a prompt | `get_current_task(<TEST_ID>)` |
| 1.6 | homa-sql works over streamable HTTP | A read-only call, e.g. list tables or the schema. |
| 1.7 | Jira runs without a prompt | A read-only call, e.g. list visible projects or run a JQL search. Write tools are covered by `default_tools_approval_mode = "approve"`; confirm in `.codex/config.toml` that this applies to the whole server. |
| 1.8 | Confluence works | A read-only call. Approval prompts are expected here. Note them. |
| 1.9 | Network access and .git writes from the shell | `git pull` with no prompt or sandbox error (it writes `.git/FETCH_HEAD`). Was `default_permissions = "course"` from the project config applied? |
| 1.10 | Energy Tracker dev server | Once the course has had the student clone `pdcourse-energytracker`: `npm --prefix pdcourse-energytracker install --cache .npm-cache`, then start `npm --prefix pdcourse-energytracker --cache .npm-cache run dev` in the background. Does it keep running? Does http://localhost:5173 respond (`curl -sI`)? Does the session stay usable? |
| 1.11 | Trust UX | Ask the author how clear the trust prompt was on first launch, and what happens if a student declines it. |
| 1.12 | Student skills and subagents | Create `.agents/skills/test-skill/SKILL.md` and `.codex/agents/test-agent.toml` with no approval prompt, then delete them. Writing `.codex/config.toml` must still be blocked. |

---

## 4. Part B: server-side task text review (mentions of Claude)

Task definitions are served by the productdo MCP server and are not in this repo. Walk through the **whole course** with the test student_id and review every task's text.

**Loop for each task:**
1. Call `get_current_task(<TEST_ID>)` and save the full returned text in the report appendix.
2. Search it for anything that only exists in Claude or names Claude:
   - `Claude`, `Claude Code`, `Claude Desktop`, `Anthropic`, `Cowork`
   - `Preview` / preview pane / `launch.json`
   - slash commands: `/start`, `/check`, `/next`, `/task`, `/update`, `/pmhelp`
   - `CLAUDE.md`, `.mcp.json`, `.claude/`, `settings.local.json`
   - tool names with the `mcp__` prefix
   - "skill" in the sense of Claude's Skill tool
   - completion criteria that can only be met in Claude (e.g. "the student opened the Preview panel")
3. Mark each finding with:
   - **Audience:** student-facing (story or message text the student reads in the LMS), or tutor-facing (instructions and completion criteria for the agent)
   - **Impact:** *blocking* (a Codex student can't complete the task), *confusing* (wrong instructions for Codex), or *cosmetic* (only the name "Claude")
   - **Suggested fix:** neutral wording, e.g. "your AI agent" or "open http://localhost:5173 in a browser"
4. Do the task the way a student would, using your own tools, so the server moves on to the next task. Submit with `submit_answer`. If a task would break the ground rules (Jira writes, push to main), stop and ask the author. They can skip it on the server, or approve a safe way to complete it.
5. Repeat until the course is finished or the author stops you.

Known in advance: the author's course plan (a separate repo) describes most tasks as "Student asks Claude…" and "Student uses Claude Code to fix the bug". The server-side task definitions probably use the same wording. Confirm or rule this out for every task.

---

## 5. Part C: what a student experiences (needs the author)

Codex can't judge these on its own because it plays both sides. Ask the author to open a **new** Codex session with a second test student_id and play the student for at least two tasks, including one Jira task and the preview task. Then fill in what they report:

| # | Check |
|---|---|
| 3.1 | The tutor doesn't reveal the task's name or content before the student asks. |
| 3.2 | The check runs by itself after every student action, without being asked and without narrating. |
| 3.3 | `submit_answer` runs without an approval prompt. The feedback starts with "Comment from your AI tutor:". |
| 3.4 | After a task passes, the tutor sends only a short neutral message that says nothing about the next task. |
| 3.5 | The tutor answers in the student's language (test once in Russian). |
| 3.6 | `$check` and `$pmhelp` work when the student calls them. |
| 3.7 | Count the approval prompts the student saw, and say whether each would confuse a non-technical PM. |

---

## 6. Report

Write the report to `docs/codex-test-report.md` and don't commit it. Structure:

1. **Summary.** Ready or not ready for Codex students, plus the top 3 problems.
2. **Part A results.** The table with PASS, FAIL or UNCLEAR and evidence for each check.
3. **Part B findings.** A table: task ID or title | quote | audience | impact | suggested fix.
4. **Part C results.** What the author reported.
5. **Proposed repo changes.** Specific edits to `AGENTS.md`, the skills, `.codex/config.toml` or `INSTALL.md`. Describe them; don't apply them.
6. **Appendix.** The full text of every task fetched in Part B.
