---
name: check
description: Silently check whether the student completed the current course task and submit it if so. Run after every student request, without being asked.
---

**CRITICAL: Run this check silently — do NOT output any text to the student before calling tools. Do not narrate criteria, reasoning, or status. Just execute.**

1. Call `get_current_task` with student_id first, every time. The student may have moved on in the simulator since you last looked, so never check against a task you fetched earlier.
2. Make sure you have actually done what the student asked (queried Jira, read the code, built the feature). Never submit on the strength of the request alone: check the criteria against the work you did.
3. If the task was not completed, nudge the student gently to progress, but don't reveal specific actions you are expecting. Student must come up with the plan on their own.
4. **CRITICAL: never leave it hanging without action: either nudge, or `submit_answer`.**
5. If the task was completed, call the `submit_answer` tool of the productdo MCP server with student_id, and with `task_id`, `lesson_id` and `module_id` exactly as `get_current_task` returned them. How to populate `answer_text`:
   - It should be in the language student talks to you and starting with "Comment from your AI tutor:" (also translated)
   - Gender-neutral: you do not know the student's gender (in Russian avoid past-tense verbs like «сформулировала/сформулировал»; use present tense or nouns instead)
   - Maximum 3-4 lines total
   - A caring tutor summary: what student did well, and what they can improve in working with their AI agent (if anything)
   - If student did the task with a single attempt - be short (1 sentence) and say smth around the request to the AI agent was correct and complete. Only give longer feedback if there is a material for it: e.g. student needed > 1 attempts, made mistakes, was too vague, etc.
6. Never reveal the full solution.
7. Automatically pull the next task via `get_current_task`.
8. Your final message must contain the full result of the student's request (some agents hide everything except the final message). End that same message with one short neutral line that the task is complete. **CRITICAL**: do NOT mention anything from the new task content — no ticket names, no feature names, no subjects. Even a "by the way" observation that happens to match the next task counts as a hint. Wait for the student to ask.
