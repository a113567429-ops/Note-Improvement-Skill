# Note-Improvement — Claude Code Skill

> A Claude Code skill that polishes your Obsidian lecture notes into clean, Cornell-style documents — without ever touching your content.

---

## What It Does

You wrote the notes. You captured the ideas. But the formatting is inconsistent, the tag files are missing, and the Cornell layout isn't quite there yet.

**Note-Improvement fixes all of that in one command.**

It reads the note you point it at, applies the Cornell layout (summary callout, cue questions, section dividers), ensures every frontmatter tag has a corresponding file in your `Tags/` folder, and backlinks everything — all while guaranteeing it will never add a fact you didn't write or delete a word you did.

### What gets improved

| Area | What changes |
| :--- | :--- |
| **Frontmatter** | Adds missing `cssclasses`, `source`, `lecturer`, `week` fields |
| **Summary** | Adds `[!summary]` callout at the top if missing |
| **Cue column** | Adds `[!cue]` question callouts to each major section |
| **Section dividers** | Inserts `---` between major sections |
| **Tag files** | Creates missing `Tags/<tag>.md` files; updates existing ones with a backlink |

### What never changes

- The actual content — every sentence, table, and example stays exactly as written
- Existing tag file content — only a backlink is added if missing
- Your vault structure — no files are moved or renamed

---

## Requirements

### 1. Obsidian Cornell Note CSS Snippet

This skill applies `cornell-left` and `cornell-border` CSS classes to your notes. For these to render correctly in Obsidian, you need the Cornell Note CSS snippet installed.

**Install the snippet:**

1. Download or create a file called `cornell-note.css` in your vault's `.obsidian/snippets/` folder
2. In Obsidian → Settings → Appearance → CSS Snippets → enable `cornell-note`

Below is a minimal working snippet. Paste it into `.obsidian/snippets/cornell-note.css`:

```css
/* Cornell Note Layout */
.cornell-left .markdown-preview-view,
.cornell-left .markdown-source-view {
  display: grid;
  grid-template-columns: 1fr 2.5fr;
  gap: 0 1.5rem;
}

/* Cue callouts go in the left column */
.cornell-left .callout[data-callout="cue"] {
  grid-column: 1;
  background-color: transparent;
  border: none;
  padding: 0;
  font-size: 0.85em;
  color: var(--text-muted);
}

/* Everything else goes in the right column */
.cornell-left .markdown-preview-view > *:not(.callout[data-callout="cue"]) {
  grid-column: 2;
}

/* Cornell border — vertical line between columns */
.cornell-border .markdown-preview-view {
  border-left: 2px solid var(--color-accent);
  padding-left: 1rem;
}
```

> **Note:** This snippet is required for the two-column Cornell layout to render. Without it, notes still work — they just display as single-column documents.

### 2. Vault Structure

The skill expects this folder layout (standard for a university Obsidian vault):

```
Vault/
├── Tags/                          # One .md file per concept tag
├── Semester X YYYY/
│   └── <Subject>/
│       ├── Note/                  # Your lecture notes live here
│       └── Lecture Slides/        # Source slides (for frontmatter links)
```

### 3. Claude Code

This is a [Claude Code](https://claude.ai/code) skill. You need Claude Code installed to use it.

---

## Installation

Copy the `SKILL.md` file into your Claude Code skills directory:

```bash
# macOS / Linux
cp SKILL.md ~/.claude/skills/note-improvement/SKILL.md

# Windows
copy SKILL.md %USERPROFILE%\.claude\skills\note-improvement\SKILL.md
```

---

## Usage

Open Claude Code in your vault directory and run:

```
/note-improvement
```

Then tell Claude which note to improve:

```
/note-improvement <current_note> Semester 1 2026/EFM/Note/9- Money and Central Banking.md </current_note>
```

Or simply say:

> "improve this note" and paste the file path.

---

## Example — Before & After

### Before

```markdown
# Money and Central Banking

Money has three functions. Fiat money is backed by government.
The central bank controls reserves...
```

### After

```markdown
---
tags:
  - EFM
  - money
  - central-banking
  - monetary-policy
source: "[[Semester 1 2026/EFM/Lecture Slides/9-Money and Central Banking.md]]"
lecturer: Aniket Baksy
week: 9
cssclasses:
  - cornell-left
  - cornell-border
---

# Money and Central Banking

> [!summary] Summary
> Money serves three functions: unit of account, medium of exchange, and store of value...

---

## What is Money?

> [!cue] What are the three functions of money?

Money has three functions. Fiat money is backed by government.
The central bank controls reserves...
```

And in `Tags/monetary-policy.md`:

```markdown
# Monetary Policy

**Monetary Policy** is the use of interest rates and reserve management by a central bank to influence economic activity.

...

## Related Notes
- [[Semester 1 2026/EFM/Note/9- Money and Central Banking|Week 9 — Money and Central Banking]]
```

---

## License

MIT — free to use, adapt, and share.
