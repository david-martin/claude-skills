---
name: simple-review
description: Interactive guided walkthrough of a document, PR, or pasted content. Breaks content into logical sections, explains each in plain language one at a time, and lets the user dig in, ask questions, or bank notes as they go. Use this skill when the user wants to review, walk through, or understand a Google Doc, pull request, file, or pasted content section by section, or when they say "simple review", "walk me through", "walk through this", "review this with me", or give you a doc/PR link and ask you to explain it.
---

# Simple Review

A guided tour of content, one section at a time. The user gives you a Google Doc, a PR link, pasted text, or a file path. You fetch the content, break it into logical sections, and walk through each one interactively.

## Structure

### Sectioning

Break the content into 3-8 sections based on its type:
- **Documents**: follow the natural structure (headings, topics). Preserve document order.
- **Pull requests**: group by functional area or feature, not by file. A change that touches auth across 3 files is one "auth" section. Separate unrelated changes (e.g. a formatting fix bundled with a feature).

Jump straight into presenting the first section. Don't show a map or outline first. At the end of the first section, briefly note how many sections remain (e.g. "2 more sections after this.") so the user knows the scale.

### Explaining each section

Lead with what it is and why it matters in 2-3 plain sentences. Then walk through the substance at a functional level: for code, what changed and what effect it has (not line-by-line); for documents, the key points and decisions. Keep each section to a few short paragraphs. The user is knowledgeable but wants to grasp things quickly without cross-referencing.

## Parking lot

The user can bank notes at any point by saying "note", "bank this", "remember", or similar. Store each note in context, acknowledge briefly ("Noted."), and continue.

When the walkthrough is done (all sections covered, or the user says "done" / "wrap up"), play back all banked notes as a clean list, in the order they were noted. Don't editorialize or reorganize. The user decides what to do with them.
