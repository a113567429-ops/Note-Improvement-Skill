---
name: note-improvement
description: Improve the currently open lecture note in the Notebook. Applies the Cornell-style layout, adds missing tags to frontmatter and the Tags folder, without adding or deleting any substantive content.
origin: local
---

# Note-Improvement

Use this skill when the user asks to improve a note, typically by naming the file path or saying "this note". The goal is layout and tag hygiene — **never add or remove conceptual content**.

## When to Use

- User says "improve this note" or "clean up this note"
- A note is missing tags, has no summary callout, or doesn't follow Cornell format
- Tags referenced in a note's frontmatter don't have corresponding files in the Tags folder

## Non-Negotiable Rules

- **Do not add information** that is not already present in the note
- **Do not delete information** — every sentence, table, and callout must remain
- Only fix: frontmatter, layout structure, callout formatting, and tag registration
- Tag files must reflect only concepts actually discussed in the note

---

## Step 1 — Read the Note

Read the full note the user has indicated. Note:
- The frontmatter tags already listed
- The cssclasses (should include `cornell-left` and `cornell-border`)
- Whether a `> [!summary]` callout exists at the top
- Whether sections use `> [!cue]` callouts for the cue column

---

## Step 2 — Read a Reference Note

Read one nearby note from the same subject folder to confirm layout conventions. Example reference notes:

- `Semester 1 2026/EFM/Note/10-GFC.md`
- `Semester 1 2026/EFM/Note/9- Money and Central Banking.md`

Use this to calibrate: heading levels, callout style, table formatting, section dividers (`---`).

---

## Step 3 — Apply Layout Fixes

Apply the Cornell-style layout **without changing any content**:

### Frontmatter (required fields)

```yaml
---
tags:
  - <subject-code>        # e.g. EFM, ECV, investment
  - <concept-tag-1>
  - <concept-tag-2>
  ...
source: "[[path/to/lecture/slide]]"
lecturer: <name>
week: <number>
cssclasses:
  - cornell-left
  - cornell-border
---
```

### Summary Callout

Immediately after the `# Title` heading, there must be a summary block:

```markdown
> [!summary] Summary
> One-paragraph summary of the note's key ideas. Write it from the existing content only.
```

### Section Cue Callouts

Each major section should have a cue question in the left column:

```markdown
## Section Title

> [!cue] What is the key question this section answers?

... existing content unchanged ...
```

### Section Dividers

Separate major sections with `---`.

---

## Step 4 — Identify Tags to Register

Collect every tag in the note's frontmatter. For each tag:

1. Check if `Tags/<tag-name>.md` exists in the Notebook
2. If it **exists** — read it, then add a wikilink to the current note under **Related Notes** if not already there
3. If it **does not exist** — create the tag file using the Tag File Format below

---

## Step 5 — Tag File Format

When creating a new tag file at `Tags/<tag-name>.md`:

```markdown
# <Tag Name>

**<Tag Name>** is <one-sentence definition based only on what the note says>.

<2–4 sentence explanation of the concept, drawn entirely from the note's existing content. Do not invent examples or add outside knowledge.>

**Key points:**
- <bullet from the note>
- <bullet from the note>

## Related Tags
- [[related-tag-1]]
- [[related-tag-2]]

## Related Notes
- [[path/to/current/note|Descriptive Link Label]]
```

When **updating** an existing tag file, only add the current note to **Related Notes** if it is not already listed. Do not change any other content.

---

## Step 6 — Verify

After all edits:

- [ ] Frontmatter has `cornell-left` and `cornell-border` in `cssclasses`
- [ ] Every frontmatter tag has a corresponding file in `Tags/`
- [ ] Each new/updated tag file links back to the note under Related Notes
- [ ] No content was added or removed from the main note body
- [ ] Summary callout exists and is accurate to the existing content
- [ ] `> [!cue]` callouts are present in each major section

---

## Reference File Locations

| Item | Location |
| :--- | :--- |
| Notes | `Semester 1 2026/<subject>/Note/<filename>.md` |
| Tag files | `Tags/<tag-name>.md` |
| Lecture slides (for `source` field) | `Semester 1 2026/<subject>/Lecture Slides/<filename>.md` |
| Reference notes | `Semester 1 2026/EFM/Note/10-GFC.md` |
