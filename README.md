# Skills

Agent skills for Claude: folders of instructions that Claude loads when a task calls for them.

| Skill | What it does |
|---|---|
| [market-competitor](skills/market-competitor/SKILL.md) | Finds what a competitor really charges (per seat, per licence, per contract) from public procurement records: UK G-Cloud price lists, UK contract awards, US state, city and university purchase orders, US federal awards, and Vendr medians for private deals. It runs a light first round with a few real examples, then asks before going deeper. |

## Install

**Claude Code**: copy the skill folder into your skills directory.

```bash
git clone https://github.com/yogevmar-oss/skills.git
cp -r skills/skills/market-competitor ~/.claude/skills/
```

To install it for one project only, copy it into that project's `.claude/skills/` instead. Claude picks the skill up in the next session.

**Claude apps**: zip the `market-competitor` folder and upload it in the Skills section of Claude's settings.

## Using market-competitor

Ask in plain words, for example:

- "How much does MongoDB Enterprise Advanced really cost per server?"
- "What do UK public bodies pay for Palantir?"
- "SolidWorks cost per license for an organisation in the US or UK"

**What it needs:**
- A browser tool, so Google search operators (`site:`, `filetype:`) work. Without one, it falls back to plain web search with lower coverage.
- `curl` and `pdftotext` (from poppler) to read the PDFs it finds.

**What it won't cover:** vendors that rarely sell to the public sector, such as ad-tech and marketing tools, barely appear in public records. For those it says so up front and leans on Vendr.

Every price in its report is labelled as a list price, a price actually paid, a contract total, an academic price or a Vendr median, with the date and a link to the source document.

## License

[MIT](LICENSE)
