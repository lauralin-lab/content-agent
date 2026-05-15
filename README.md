# Content Agent — Claude Code Skill

A multi-founder content agent for building **founder IP** on LinkedIn, Twitter/X, and Reddit. Generates daily, on-brand posts by combining each founder's persona, trending topics, viral case studies, and product context.

Built for marketers and operators managing social media for multiple founder clients.

## What It Does

```
/content-agent daily
```

Runs a 4-stage pipeline for each founder:

1. **Trending Topics** — Searches for today's hot topics in each founder's vertical
2. **Viral Case Mining** — Finds high-performing posts from similar personas, extracts patterns (hooks, structures, CTAs)
3. **Content Generation** — Produces 2-3 ready-to-post options per platform, written in each founder's authentic voice
4. **Analytics** — Tracks post performance, identifies what's working, adjusts strategy

Each founder has a YAML config file with their story, persona (人设), product, voice guidelines, and platform preferences.

## Commands

| Command | What it does |
|---------|-------------|
| `/content-agent setup @name` | Onboard a new founder (interactive) |
| `/content-agent daily` | Run full pipeline for all founders |
| `/content-agent daily @name` | Run full pipeline for one founder |
| `/content-agent trends @name` | Research today's trending topics |
| `/content-agent cases @name` | Find viral posts from similar personas |
| `/content-agent generate @name` | Generate posts (after trends gathered) |
| `/content-agent analytics @name` | Analyze performance + extract patterns |
| `/content-agent list` | Show all configured founders |

## Install

### Quick Install

```bash
git clone https://github.com/lauralin-lab/content-agent.git ~/.claude/skills/content-agent
```

### Manual Install

1. Clone or download this repo
2. Copy contents to `~/.claude/skills/content-agent/`
3. Restart Claude Code — the skill auto-registers

### Verify

In Claude Code, type `/content-agent list` — if it responds, you're set.

## Setup a Founder

Two ways to onboard a client:

**Interactive (recommended):**
```
/content-agent setup @clientname
```
Claude will interview you for the founder's story, persona, product info, etc.

**Manual:**
1. Copy `founders/_template.yaml` to `founders/clientname.yaml`
2. Fill in all fields
3. Run `/content-agent daily @clientname` to test

## Founder Config

Each founder's YAML config includes:

- **Identity** — name, company, LinkedIn, Twitter
- **Story** — background, career path, why they started the company
- **Persona (人设)** — core identity, archetype, differentiator, values
- **Product** — what they built, value props, target users
- **Platform config** — which platforms, language (English/Chinese/both), posting frequency
- **Trend sources** — where to look for hot topics (Twitter, LinkedIn, Reddit, HN, 小红书, etc.)
- **Content pillars** — topic categories with target ratios
- **Voice guidelines** — tone, style, vocabulary, things to avoid
- **Example posts** — real posts for tone calibration

See `founders/_template.yaml` for the full schema.

## Directory Structure

```
content-agent/
├── SKILL.md              ← Skill definition (auto-loaded by Claude Code)
├── founders/             ← One YAML per founder client
│   ├── _template.yaml    ← Copy this for new founders
│   └── {name}.yaml
├── references/
│   └── platforms.md      ← LinkedIn/Twitter/Reddit best practices
├── output/               ← Generated content (git-ignored)
│   └── {name}/{date}/
│       ├── trends.md
│       ├── cases.md
│       └── posts.md
└── analytics/            ← Performance tracking (git-ignored)
    └── {name}/
```

## Supported Platforms

| Platform | Language | Notes |
|----------|----------|-------|
| LinkedIn | EN / ZH | Professional storytelling, no links in post body |
| Twitter/X | EN / ZH | Hot takes, threads, punchy commentary |
| Reddit | EN | Community-first, genuinely helpful, not promotional |
| 小红书 | ZH | Works with the `xiaohongshu` skill if installed |

## Requirements

- [Claude Code](https://claude.ai/code) CLI, desktop app, or web app
- Web search enabled (for trend scraping and case mining)

## Tips

- **Fill in voice guidelines carefully** — the quality of generated posts depends heavily on good example posts and tone descriptions
- **Review before posting** — the agent generates drafts, not final posts. Always review and adjust
- **Update configs over time** — as you learn what works for each founder, update their YAML (especially `example_posts` with top performers)
- **Run analytics weekly** — feed back performance data to improve content strategy

## License

MIT
