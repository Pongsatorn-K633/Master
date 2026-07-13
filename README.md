# Master — Research Paper Vault

An Obsidian vault for reading research papers and turning them into structured
notes. Papers are imported as PDFs, each gets a note with metadata, and a Claude
Code skill (`paper-memo`) reads the PDF and writes a detailed memo into the note.

The whole vault lives in git, so a fresh laptop is one `git clone` away from a
fully working setup — notes, PDFs, plugin config, and the memo skill all
included.

---

## How the vault is wired

```
Master/                          ← the vault = the git repo = the Claude Code project
├── Assets/                      ← source PDFs (one per paper)
├── Literature Notes/            ← one note per paper (metadata + memo)
├── .obsidian/                   ← Obsidian config + plugins (hidden in Obsidian)
├── .claude/
│   └── skills/
│       └── paper-memo/          ← the memo-writing skill
├── .gitignore
└── README.md                    ← this file
```

The flow for each paper:

1. **Import** — the PDF/metadata importer plugin adds the PDF to `Assets/` and
   creates a matching note in `Literature Notes/` with frontmatter (paper id,
   title, authors, abstract, pdf link, url, tags).
2. **Memo** — in Claude Code, say *"memo this paper"*. The `paper-memo` skill
   reads the PDF from `Assets/`, finds the note in `Literature Notes/`, and
   appends a structured memo (TL;DR, method, results, critique, relevance,
   read-next) below the plugin's frontmatter. If no note exists yet, it creates
   one in the same schema first.

`Assets/` and `Literature Notes/` stay paired: same title, PDF vs. note.

---

## First-time setup on a new laptop

### 1. Install the tools
- **Obsidian** — https://obsidian.md
- **Git** — https://git-scm.com (or `winget install Git.Git` on Windows)
- **Claude Code** — https://docs.claude.com/en/docs/claude-code (needs Node.js)
- **VS Code** (optional but recommended) — to run Claude Code alongside the files

### 2. Clone the vault
```bash
git clone <your-repo-url> Master
cd Master
```
This pulls everything: notes, PDFs, the `.claude` skill, and the `.obsidian`
config.

### 3. Open it in Obsidian
Obsidian → **Open folder as vault** → select the `Master` folder.

Because `.obsidian/` came down with the clone, your plugins, hotkeys, and theme
are already configured. If Obsidian prompts to **trust the author and enable
community plugins**, accept it (community plugins are disabled by default in a
new vault for safety).

> **Note:** Obsidian hides folders that start with a dot, so you won't see
> `.claude/` or `.obsidian/` in the file list. That's expected — they're on disk
> and working.

### 4. Confirm the community plugins are on
This vault needs the following community plugins installed and enabled:

- **Colored Tags** — color-codes tags so they're easier to tell apart
- **Paper Importer** — imports a paper's PDF into `Assets/` and creates its
  metadata note in `Literature Notes/`
- **PDF++** — annotate and work with PDFs directly inside Obsidian
- **Surfing** — browse the web (e.g. arXiv pages) inside Obsidian

Settings → **Community plugins** → check that each one is installed and
enabled. If a plugin's *code* didn't sync (some setups gitignore plugin
binaries), click **Browse**, reinstall it by name, and your settings (which did
sync) will re-apply.

### 5. Point Claude Code at the vault
Open the `Master` folder in VS Code (or `cd Master` in a terminal) and start
Claude Code there. It automatically finds the skill in `.claude/skills/`. Test
it: *"memo the LAVAD paper"* (or any paper already in `Assets/`).

You're set. Same steps on every new machine.

---

## Daily use

**Add and memo a paper**
1. Import the paper with the plugin (PDF lands in `Assets/`, note in
   `Literature Notes/`).
2. In Claude Code: *"memo this paper"* → the memo appears in the note.
3. Read/edit in Obsidian.

**Save your work to git**
```bash
git add -A
git commit -m "Add memo: <paper title>"
git push
```

**Pull changes on another machine**
```bash
git pull
```

---

## What's in git and what isn't

Committed (defines how the vault works — recreating it by hand is painful):
- All notes in `Literature Notes/` and anywhere else
- The **PDFs** in `Assets/` (research PDFs are small enough for plain git — see
  note below)
- `.claude/` — the memo skill
- `.obsidian/` — plugin config, hotkeys, theme (minus volatile workspace state)

Ignored (big, regenerable, machine-specific, or noisy) — see `.gitignore`:
- `.obsidian/workspace.json` — pane layout / cursor state; changes constantly
- `.trash/` — Obsidian's local trash
- OS junk (`.DS_Store`, `Thumbs.db`)

### About the PDFs
Research PDFs are typically 1–20 MB, well under GitHub's 100 MB per-file limit,
so **plain git handles them — no Git LFS needed.** Keep the repo **private**
(papers may be copyright-restricted, and notes contain your own unfiltered
critiques). GitHub suggests keeping a repo under ~1 GB, with a soft warning
around 5 GB; a few hundred papers stays well within that. If you ever
accumulate enough PDFs to approach those limits, switch `Assets/*.pdf` to Git
LFS (10 GB free storage/bandwidth per month on Free/Pro) or host them in
external object storage and keep only the notes in git.

---

## Important: don't double-sync

Do **not** run git **and** a live sync service (Obsidian Sync, iCloud, Dropbox,
Google Drive) over this same folder with both actively writing — they race and
can corrupt files. Pick one as the real sync mechanism. Recommended: use **git**
for syncing across machines, and keep the vault folder outside any cloud-synced
directory.

---

## The paper-memo skill

Lives in `.claude/skills/paper-memo/SKILL.md`. It's version-controlled with the
vault, so editing and improving it is just a normal commit. It:
- reads the source PDF from `Assets/`
- appends a structured memo into the matching note in `Literature Notes/`,
  preserving the plugin's frontmatter
- creates a note in the plugin's schema if none exists yet
- never edits the plugin's Properties (suggests tag changes in chat instead)