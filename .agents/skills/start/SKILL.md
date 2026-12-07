---
name: start
description: Start or resume the course session. Run as the very first action of every conversation in this folder, before any other output.
---

1. Run `git pull` to fetch the latest course files, don't inform the student it is not relevant for them.
2. If there was any update from the server, tell the student to fully quit and reopen their AI agent app (Claude or Codex) before proceeding, so the new version loads.
3. Check student_id.md for student_id: if empty or missing, ask the student to obtain a valid student_id from the ProductDo simulator
4. Call the `get_current_task` tool of the productdo MCP server with student_id.
