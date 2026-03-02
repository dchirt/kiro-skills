# Kiro Skills

A collection of reusable skills for [Kiro](https://kiro.dev).

## Installation

Symlink a skill directory into `~/.kiro/skills/`:

```bash
ln -s /path/to/kiro-skills/visual-explainer ~/.kiro/skills/visual-explainer
```

Kiro picks up the skill automatically on the next session.

## Skills

### visual-explainer

Generates self-contained HTML pages for technical diagrams, data tables, diff reviews, plan audits, slide decks, and project recaps.

Output goes to `~/.kiro/diagrams/` and opens in your browser.

**Capabilities** — ask the agent naturally:

- "Draw a diagram of our auth flow"
- "Do a diff review"
- "Generate a visual plan for this feature"
- "Review this plan against the codebase"
- "Give me a project recap"
- "Fact-check this doc against the code"
- "Make it a slide deck" (append to any of the above)

Detailed workflow guides live in `visual-explainer/prompts/` — the agent reads these as reference material when you trigger a capability.

Adapted from [nicobailon/visual-explainer](https://github.com/nicobailon/visual-explainer) (MIT) and inspired by [Anthropic's frontend-design skill](https://github.com/anthropics/skills).

## License

MIT
