# canvas-skill

**Cursor Canvas skill** — teaches an agent when and how to produce `.canvas.tsx` artifacts (live React apps that open beside the chat), including the bundled SDK type declarations (`sdk/*.d.ts`).

## Origin

Extracted verbatim from Cursor's bundled agent skills (`~/.cursor/skills-cursor/canvas/`). Published for study and cross-agent reference.

- **This is not an official mirror.** Copyright belongs to Anysphere (Cursor). No license is granted by this repo; refer to Cursor's terms of service.
- Not affiliated with or endorsed by Anysphere.

## Contents

```
SKILL.md      # full skill instructions (triggers, design guidance, self-check)
sdk/          # public SDK surface: charts, DAG layout, diff view, forms,
              # todo lists, theme tokens, usage bars, hooks (.d.ts declarations)
```

## Use elsewhere

The SKILL.md guidance (when to use a canvas, anti-slop design rules) is portable to any agent that renders standalone analytical artifacts. The `sdk/` declarations are Cursor-specific.
