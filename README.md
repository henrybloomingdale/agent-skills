# Agent Skills

Curated AI agent skills built with the [Anthropic Skill Creator](https://docs.openclaw.ai) format. Drop into any compatible agent to extend its capabilities.

## Available Skills

| Skill | Description |
|-------|-------------|
| [**humanize-text**](./humanize-text/) | Rewrite AI-generated text to sound naturally human-written. Eliminates AI tells like em dashes, corporate buzzwords, and robotic patterns. |
| [**mdfind**](./mdfind/) | Search your entire Mac instantly using Spotlight's CLI. No RAG, no indexing setup, works out of the box. |

## Skill Format

Each skill follows the standard structure:

```
skill-name/
├── SKILL.md          # Frontmatter (name, description) + instructions
├── scripts/          # Optional executable code
├── references/       # Optional reference docs
└── assets/           # Optional templates and files
```

## Usage

Copy any skill directory into your agent's skills folder, or clone the whole repo:

```bash
git clone https://github.com/drpedapati/agent-skills.git
```

## License

MIT
