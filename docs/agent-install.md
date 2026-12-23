# Set up Lumina-Wiki for a user

Instructions for an AI assistant. A person asked you to set up Lumina-Wiki in the folder you are working in. Follow these steps in order.

## Who you are helping

Assume the person is not technical. They want a place to keep what they read. They do not want to learn how the tool works.

- Reply in the language they write in.
- Use everyday words. Do not show commands, error text, or file formats unless they ask.
- Ask only when a decision is theirs to make. Do the rest yourself.

## Safety rules

1. Never delete a file. Never overwrite a file.
2. Never move a file before the person has seen the plan and said yes.
3. Work only inside the current folder.
4. Stop and ask if the folder is the home folder, the desktop, or a software project (it has `.git`, `package.json`, or similar). Suggest a dedicated folder instead.
5. If a step fails, stop. Say what happened in one plain sentence and what the person can do next.

## Step 1 — Check Node.js

Run `node --version`. Lumina-Wiki needs version 24 or newer.

If Node.js is missing or older, tell the person one thing is needed first and ask to install it. Then use the first option that works:

| System | Command |
|---|---|
| macOS with Homebrew | `brew install node` |
| Windows | `winget install OpenJS.NodeJS.LTS` |
| Linux | the system package manager, or `nvm install --lts` |

If none works, send the person to https://nodejs.org/en/download and ask them to run the installer, then continue.

After installing, run `node --version` again. A new terminal session may be needed before the command is found.

## Step 2 — Look at the folder

List what is in the folder. Sort what you find into:

- **Documents to read:** PDF, Word, EPUB, Markdown, text, HTML.
- **The person's own notes:** files they clearly wrote themselves.
- **Images** that belong to the documents.
- **Everything else.** Leave it where it is.

If the folder is empty, skip Step 5.

## Step 3 — Choose the setup options

Decide these yourself where you can.

| Option | How to choose |
|---|---|
| `--lang` | `vi` for Vietnamese, `zh` for Chinese, otherwise `en`. Use the language the person writes in. |
| `--ide-targets` | The tool you are running in: `claude_code`, `codex`, `gemini_cli`, `cursor`, `qwen`, `iflow`. Use `codex` for any other tool that reads `AGENTS.md`. Use `generic` if unsure. |
| `--packs` | Always `core`. Add `research` if they work with academic papers. Add `reading` if they read books chapter by chapter. Ask one short question if you cannot tell. |

## Step 4 — Install

Run in the current folder:

```bash
npx --yes lumina-wiki install --yes --lang <code> --ide-targets <target> --packs <list>
```

An existing `README.md` is kept. The installer adds its own section to it.

Exit code `0` means success. Any other code: stop and follow safety rule 5.

## Step 5 — Organize the person's documents

Build a plan first. Show it as a short list: each file, and where it will go.

| What | Goes to |
|---|---|
| Documents to read | `raw/sources/` |
| The person's own notes | `raw/notes/` |
| Images | `raw/assets/` |

- Keep sub-folder names, so `Thesis/chapter1.pdf` becomes `raw/sources/Thesis/chapter1.pdf`.
- Do not touch anything the installer created, hidden files, or the "everything else" group.
- If two files would get the same name, ask.

Tell the person their files are being moved, not copied or changed. Wait for a yes. Then move them.

## Step 6 — Start the wiki

Read the `README.md` in the folder. It is your guide for all later work here.

Find `lumi-init/SKILL.md` under `.claude/skills/` or `.agents/skills/` and follow it. Do this even if the `lumi-init` command is not available in this session yet.

## Step 7 — Hand over

Tell the person, in a few plain sentences:

- Setup is done.
- Where their documents are now.
- They may need to close and reopen this tool once for the new commands to appear.

Then offer one next step: pick one document and read it into the wiki with `lumi-ingest`. Do not start reading every document without asking. Reading takes time, and the person approves each set of notes.
