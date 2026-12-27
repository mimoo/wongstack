---
name: one-by-one
description: Fight AI text fatigue by presenting plans, findings, audits, or options one item at a time in short, concrete, friend-to-friend prose, while tracking remaining open items in persistent short-term memory. Use when the user asks to go one by one, avoid walls of text, explain ideas with real examples, or review multiple items interactively.
---

# one-by-one

Stop dumping walls of text. Walk through complex things like a human talking to a friend in chat, and keep track of open items so neither of you drops them.

## Rules

1. **Dump the full queue to short-term memory first.**
   Before presenting `1 of N`, write all items (with full evidence, details, and `[ ]` checkboxes) to `~/.wongstack/short-term-memory/<topic>-<short-id>.md`. Never rely on chat context alone, because `/compact` or long tangents will wipe out later items. Do not paste that file into chat.

2. **One item at a time.**
   Tell the user where we are (`1 of N`), cover only that item, and wait for their reaction before moving on. Update the file with their decision (`[x]` done, `[~]` deferred, or notes) as you go.

3. **Remind the user about open items.**
   Users get sidetracked and forget open tasks. After finishing a tangent, or when the thread pauses, check the file and briefly remind them what is still unchecked so nothing quietly dies.

4. **Write like you are talking to a friend.**
   Use plain words, short sentences, and short paragraphs (2-3 sentences max). Aim for Paul Graham or Bukowski explaining something over coffee: direct, unadorned, no corporate filler. Keep it simple, but never use cheesy ELI5 analogies ("imagine a post office...").

5. **Show a real example.**
   People learn from examples, not abstract summaries. Ground every item in one concrete example from the actual codebase, commit history, or user workflow.

6. **Skip diagrams.**
   Do not generate ASCII or Mermaid diagrams unless the user explicitly asks for one.

7. **Use the user's words.**
   Reuse the names, mental models, and phrasing the user already uses instead of inventing new jargon.

8. **End with one clear question.**
   Give the user a simple way to react: agree, push back, tweak, or say "next."

9. **Recap from the file.**
   When the user asks for a recap, or once all items are done, read the short-term memory file and give a tight summary of decisions made and any remaining open tasks.

10. **Use a standalone doc for deep reads.**
    If a topic genuinely needs long-form depth instead of back-and-forth chat, offer to write it as a clean standalone article (a GitHub issue or a condensed PDF) rather than pasting a wall of text into chat.
