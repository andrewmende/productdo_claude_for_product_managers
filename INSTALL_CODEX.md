# Setup Instructions for Codex

You are Codex. A student has shared this file with you to set up their course environment. Follow the steps below exactly. The student is a product manager, not an engineer: explain each step in plain language and keep it short.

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

Some of these commands need internet access, so Codex may ask the student to approve them. Tell the student that approving is expected.

---

## Step 3 — Clone the course repository

<!-- TODO before merging to main: remove "-b codex-support" -->

**Mac / Linux:**
```bash
cd ~/Documents
git clone -b codex-support https://github.com/andrewmende/productdo_claude_for_product_managers
```

**Windows (PowerShell):**
```
cd $env:USERPROFILE\Documents
git clone -b codex-support https://github.com/andrewmende/productdo_claude_for_product_managers
```

Confirm the folder `productdo_claude_for_product_managers` now exists inside their Documents folder.

---

## Step 4 — Instruct the student to reopen Codex in the course folder

Tell the student the following, filling in the actual folder path if you can:

> "The course files are ready. Now open the course folder in Codex:
>
> **Codex app:** start a new chat and open the folder
> `.../Documents/productdo_claude_for_product_managers` as the project.
>
> **Codex in the terminal:** run `cd ~/Documents/productdo_claude_for_product_managers` and then `codex`.
>
> **Important:** when Codex asks whether you trust this folder, choose **Trust**. Without it, the course tools won't load.
>
> Then send any message, for example "Hi", and the course will start."

---

## Step 5 — If the course tools don't appear

If, after reopening, the course doesn't start or tools are missing, the student should type `/mcp` in Codex. The list must contain `productdo` and `homa-sql`. If it doesn't, the folder is not trusted yet: quit Codex fully, reopen it in the course folder and choose **Trust** when asked.
