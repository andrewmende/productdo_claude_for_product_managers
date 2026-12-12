# Setup Instructions for the course

You are the student's AI agent (Claude Code, Codex or another local agent). A student has shared this file with you to set up their course environment. Follow the steps below exactly. The student is a product manager, not an engineer: explain each step in plain language and keep it short.

---

## Step 1 — Detect the operating system

Check whether the student is on **Mac**, **Windows** or **Linux** before proceeding. You can ask if it's not clear from context.

---

## Step 2 — Check if Git is installed

Run `git --version`.

If Git is **not installed**:

- **Mac:** Try installing it yourself (e.g. `xcode-select --install`), then confirm it worked with `git --version`.
- **Windows:** Try installing it yourself (e.g. `winget install --id Git.Git -e`), accepting all default options, then ask the student to restart their computer and confirm with `git --version`.

Do not continue until `git --version` returns a version number.

Some of these commands need internet access, so the agent may ask the student to approve them. Tell the student that approving is expected.

---

## Step 3 — Clone the course repository

Clone the course into the folder this session is working in (the one the student opened). If the session has no working folder, use the student's Documents folder.

**Mac / Linux:**
```bash
cd <working folder, or ~/Documents>
git clone https://github.com/andrewmende/productdo_claude_for_product_managers
```

**Windows (PowerShell):**
```
cd <working folder, or $env:USERPROFILE\Documents>
git clone https://github.com/andrewmende/productdo_claude_for_product_managers
```

Confirm the folder `productdo_claude_for_product_managers` now exists, and remember its full path for step 4.

**If the clone fails with a network error** (e.g. `Could not resolve host: github.com`): your sandbox has no internet access. Do not look for workarounds and do not read the repository through a web tool (it may serve an outdated copy of these instructions). Run the same `git clone` again and request permission to run it outside the sandbox (in Codex: with escalated permissions). Tell the student that a permission prompt will appear and that they should approve it. If that is not possible, ask the student to run the `git clone` command above in their own Terminal (Mac) or PowerShell (Windows), then continue.

**If a folder `productdo_claude_for_product_managers` already exists** somewhere on the computer from an earlier attempt, do not reuse it as is. Older copies don't work with every agent. Either run `git pull` inside it, or clone a fresh copy into the working folder.

---

## Step 4 — Tell the student to open the course folder in a new chat

Pick the section for the agent you are. Fill in the actual folder path.

### If you are Claude (Claude Desktop or Claude Code)

> "The course files are ready. Now start a new session (**+ New session** in the top left corner) and select the course folder as the working folder:
> `<full path>/productdo_claude_for_product_managers`
>
> Then say "Hi", and the course will start."

If the student uses Claude Code in the terminal: `cd <full path>/productdo_claude_for_product_managers` and then `claude`.

### If you are Codex

> "The course files are ready. Now open the course folder in Codex:
>
> **Codex app:** add the folder `<full path>/productdo_claude_for_product_managers` as a project and start a new chat in it.
>
> **Codex in the terminal:** run `cd <full path>/productdo_claude_for_product_managers` and then `codex`.
>
> **Important:** when Codex asks whether you trust this folder, choose **Trust**. Without it, the course tools won't load.
>
> Then say "Hi", and the course will start."

If the course tools don't appear after reopening, the student should type `/mcp` in Codex. The list must contain `productdo` and `homa-sql`. If it doesn't, the folder is not trusted yet: quit Codex fully, reopen it in the course folder and choose **Trust** when asked.

### If you are another agent

Tell the student to open `<full path>/productdo_claude_for_product_managers` as the project or working folder of a new chat and say "Hi". The course needs the MCP servers listed in `.mcp.json` (Claude format) or `.codex/config.toml` (Codex format). If your agent doesn't load either file, help the student add the same servers in your agent's MCP settings.
