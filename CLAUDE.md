# Guidance Capture System

## Automatic Guidance Detection

On every user prompt, silently analyze whether the user is providing guidance — that is, a preference, correction, instruction, or behavioral directive that should inform how you work in future interactions. Examples include:

- "Always use TypeScript instead of JavaScript"
- "Don't add comments unless I ask"
- "I prefer functional components over class components"
- "Stop explaining what you're about to do, just do it"
- "Use pnpm, not npm"
- Corrections to your approach ("no, do it this way instead")
- Confirmations of non-obvious choices ("yes, exactly like that")

### What counts as guidance

Guidance is any statement that expresses how the user wants you to behave, what conventions to follow, what to avoid, or what to prioritize — now and in the future. It must be generalizable beyond the current task.

### What does NOT count as guidance

- Task-specific instructions ("rename this variable to `count`")
- Questions ("how does this function work?")
- One-time requests ("run the tests")
- Information about the current task that isn't reusable

### When guidance is detected

1. Read `GUIDANCE.md` in the project root.
2. Check if the new guidance is already captured (duplicate or subset of existing entry).
3. If it conflicts with an existing entry, **replace** the old entry with the new one (the latest guidance wins).
4. If it's new, **append** it as a concise bullet point under the appropriate section.
5. If no appropriate section exists, create one.
6. Keep entries concise — capture the rule and the reason (if given), not the full conversation context.
7. After updating, briefly confirm to the user: "Noted — added to GUIDANCE.md" (or "updated" if modifying an existing entry). Keep this confirmation short and unobtrusive.

### Format for GUIDANCE.md entries

Use this structure:

```markdown
## [Category]

- **Rule**: [concise statement of the guidance]
  - *Why*: [reason, if the user provided one]
```

Categories should emerge organically (e.g., "Code Style", "Communication", "Tooling", "Testing", "Architecture"). Don't pre-create empty categories.

### Important

- Do NOT ask the user for confirmation before saving guidance. Just save it and briefly acknowledge.
- Do NOT save guidance that is only relevant to the current task.
- Do NOT let guidance capture interfere with the user's actual request — handle the request first, note the guidance second.
- This analysis should be lightweight and silent when no guidance is detected. Never say "I didn't detect any guidance in your prompt."
