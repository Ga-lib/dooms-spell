![Dooms Spell: a design skill for AI assistants](assets/preview.png)

# Dooms Spell

A design skill for AI assistants. It helps with websites, app screens, posters, slides, social posts, packaging, logos and brand identity.

It asks which style you want first, designs with clear rules, then checks its own work.

## What is inside

| Area | What you get |
|---|---|
| Process | A short brief, style choice, design, then a check |
| Principles | 14 design principles, Japanese aesthetics, composition and perception |
| Styles | Current trends and classic graphic styles, with when to use each |
| Colour | Basics, softer alternatives to pure colours, gradients, ready combinations |
| Type | What each font family says, pairings, 12 font and colour sets with measured contrast, licence basics |
| Layout | Grid systems and textures |
| Interface | States, spacing, focus, reduced motion, free accessibility checkers |
| Brand | Logo versions, optical fixes, brand guides, rebrand questions |
| Social | Instagram sizes, safe zones and formats |
| Anti-generic | Steps to avoid work that looks templated or cheap |

The whole skill is one readable file: [`skills/dooms-spell/SKILL.md`](skills/dooms-spell/SKILL.md).

## Install

**Claude Code**

```
/plugin marketplace add Ga-lib/dooms-spell
/plugin install dooms-spell@dooms-spell
```

**Agents that support the `skills` CLI**

```
npx skills add Ga-lib/dooms-spell
```

**By hand**

Copy the `skills/dooms-spell` folder into your agent's skills folder (for Claude Code, `~/.claude/skills/`). In apps that accept uploaded skills, zip that folder and upload it.

## Try it

- "Design a poster for a weekend food fair."
- "Review this landing page. Why does it look generic?"
- "Make a logo and colour system for a small coffee brand."

## Notes

- Trends, platform sizes and licence terms change. Check the current official rule before you rely on one.
- Check colour contrast on your own final design.
- The content is a summary, in original wording, of ideas gathered from public design posts and articles. No third-party artwork is included.

## Contributing

Issues and pull requests are welcome. If something is wrong or out of date, please say which part and share a source.

If this skill helps you, a star makes it easier for others to find.

## License

[MIT](LICENSE)
