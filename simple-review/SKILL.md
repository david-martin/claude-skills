---
name: simple-review
description: Interactive guided walkthrough of a document, PR, or pasted content. Breaks content into logical sections, explains each in plain language one at a time, and lets the user dig in, ask questions, or bank notes as they go. Use this skill when the user wants to review, walk through, or understand a Google Doc, pull request, file, or pasted content section by section, or when they say "simple review", "walk me through", "walk through this", "review this with me", or give you a doc/PR link and ask you to explain it.
---

# Simple Review

Guided walkthrough of content, one section at a time.

## Flow

1. **Scan**: Fetch the content. Identify 3-8 logical sections silently (don't show the outline).
   - Documents: follow natural structure (headings, topics).
   - PRs: group by functional area, not by file.
2. **Present section 1**: Start with a concise summary (2-3 sentences: what it is, why it matters). After the first section, note how many remain ("4 more sections after this.").
3. **Wait for the user**. They can:
   - **next** — advance to the next section
   - **more** / **dig in** — expand the current section with more detail
   - **skip** — skip to the next section without detail
   - **jump to N** — go to section N directly
   - **note [text]** / **bank this** — save a note to the parking lot
   - **done** / **wrap up** — end the walkthrough early
   - Or ask any question about the current section.

Keep summaries short. Load detail only when the user asks for it (progressive disclosure).

## Parking lot

Maintain a parking lot. Acknowledge each note briefly ("Noted.") and continue. When the walkthrough ends, play back all notes as a clean list in order. Don't editorialize.
