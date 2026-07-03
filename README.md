# anti-ai-writing

A Claude Skill that stops Claude from writing text that reads like it was written by an AI.

You know the pattern the moment you see it: a broad wind-up intro ("In today's fast-paced digital world..."), a body chopped into bullet lists, **bold** on every second term, an em-dash in every sentence, and a conclusion that politely restates everything you just read. No opinion, no examples, no specifics — just perfectly even, perfectly forgettable prose.

This skill injects a mandatory set of writing rules whenever Claude drafts or edits prose: it bans the stock filler phrases (in Russian and English), kills the intro-bullets-conclusion skeleton, demands concrete facts and a real point of view in every paragraph, and enforces restraint with bold text and em-dashes. The result reads like a person wrote it.

## What's inside

```
anti-ai-writing/
├── README.md
├── LICENSE
├── .gitignore
└── anti-ai-writing/
    └── SKILL.md        # the skill itself — all rules in one file
```

The skill is a single `SKILL.md` with no scripts or dependencies. It triggers automatically on any substantial prose task: articles, posts, essays, emails, marketing copy, reports, scripts.

## Installation

### Claude Code — per project

```bash
git clone https://github.com/YOUR_USERNAME/anti-ai-writing.git
mkdir -p .claude/skills
cp -r anti-ai-writing/anti-ai-writing .claude/skills/
```

### Claude Code — global (all projects)

```bash
git clone https://github.com/YOUR_USERNAME/anti-ai-writing.git
mkdir -p ~/.claude/skills
cp -r anti-ai-writing/anti-ai-writing ~/.claude/skills/
```

### Claude.ai / Claude Desktop / Cowork

1. Open **Settings → Capabilities → Skills** (naming may vary slightly by surface).
2. Upload or add the `anti-ai-writing` folder containing `SKILL.md`.
3. Enable the skill. It will trigger automatically on writing tasks.

## Verifying it works

Ask Claude to write a short post or essay on any topic, for example:

> Write a short blog post about why code reviews matter.

Without the skill, you'll typically get: a generic opening sentence about software development, three to five bulleted sections, liberal bold, and a "In conclusion, code reviews are essential..." wrap-up.

With the skill active, the same request should produce continuous prose that opens with an actual point, contains specific examples or numbers, takes a position, and ends when the argument ends — no summary paragraph. If you still see "It's important to note" or a bullet-list body, the skill isn't loaded.

## Customizing

All rules live in [anti-ai-writing/SKILL.md](anti-ai-writing/SKILL.md). To adapt it to your own style:

- **Banned phrases** — edit section 5. Add clichés specific to your language, industry, or the phrases you personally can't stand. Delete entries you actually want to allow.
- **Formatting rules** — section 6 controls bold and em-dash usage. Loosen or tighten to taste (e.g. if you like em-dashes, relax that rule).
- **Voice** — section 4 pushes for opinionated writing. For strictly neutral contexts (legal, compliance docs), soften it or add an exception.
- **Self-check** — sections 8–9 are the checklists Claude runs before finishing. Keep them in sync with any rules you change.

Changes take effect the next time the skill is loaded — no build step, it's just markdown.

## License

[MIT](LICENSE)
