# tenzoki claude plugins

A collection of Claude Code plugins for AI agent orchestration, writing, and style analysis.

## Quick start

Add the marketplace and install a plugin — two commands, done.

```bash
# In Claude Code, add the marketplace
/plugin marketplace add tenzoki/claude-plugins

# Install a plugin
/plugin install fusion@tenzoki-plugins
/plugin install flight@tenzoki-plugins
/plugin install stilwerk@tenzoki-plugins
/plugin install scout@tenzoki-plugins
/plugin install verlag@tenzoki-plugins
/plugin install howtocc@tenzoki-plugins
/plugin install lmtutor@tenzoki-plugins
```

## Available plugins

| Plugin | Description |
|--------|-------------|
| [**fusion**](https://github.com/tenzoki/fusion) | AI agent orchestration framework with 14 specialized agents, compliance guard, churn detection, and live monitoring. |
| [**flight**](https://github.com/tenzoki/flight) | Lightweight AI work companion for non-technical users — single agent, document analysis, well-styled outputs, RFP writing and review, audio, notes and office files to text, open-task tracking in `flight-workbench/memos/`. A flightweight cousin of fusion. |
| [**stilwerk**](https://github.com/tenzoki/stilwerk) | Style analysis, authorship attribution, and text transformation. Combines quantitative stylometry with AI-assisted qualitative analysis. |
| [**scout**](https://github.com/tenzoki/scout) | Deep web research that returns a cited, cross-verified report. Zero-setup breadth core, optional browser-use depth layer and SearXNG search backend, usable as the `scout:scout` sub-agent from other agents. |
| [**verlag**](https://github.com/tenzoki/verlag) | Publishing pipeline for Markdown manuscripts: DIN A4 PDF, website article, LinkedIn teaser, KDP paperback with CMYK cover and KDP ebook from one YAML file. Skills in German. |
| [**howtocc**](https://github.com/tenzoki/howtocc) | One skill that answers what Claude can and cannot do and which building block, plan or working method fits a task. Built from the guide *Apply Claude* (November 2026); also usable as an uploaded skill in the Claude apps. |
| [**lmtutor**](https://github.com/tenzoki/lmtutor-skill) | Create and update lmtutor knowledge bases from your sources with `/lmtutor:create-kb` and `/lmtutor:update-kb`. Every result is gated by a bundled validator that mirrors `lmtutor check -strict`; learner progress is kept intact across updates. Needs `python3` (3.8 or later). |

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) v2.0.12 or higher
- Node.js 18+ (for fusion's TypeScript hooks)
- Python 3.10+ (for stilwerk's CLI tools, fusion's monitor)
- Flight needs neither — it runs on Claude Code alone (Python only if you ask it to produce `.pptx` / `.xlsx` / `.docx`; a local Whisper install only if you ask it to transcribe audio).
- Verlag needs pandoc, xelatex (BasicTeX), librsvg, ghostscript, poppler, epubcheck and Python 3 with PyYAML, Pillow and pikepdf; it checks them before every build and names the install command for anything missing.
- Scout's breadth core needs only Claude Code. Its optional depth layer needs `uv`/`uvx` and your own `ANTHROPIC_API_KEY`; its optional SearXNG backend needs Docker.

## Installing plugins

After adding the marketplace, you can browse available plugins:

```bash
# See what's available
/plugin

# Install by name
/plugin install stilwerk@tenzoki-plugins

# Verify installation
/help
```

Stilwerk's commands will show up as `/stilwerk:analyze`, `/stilwerk:transform`, etc.

## Updating

Claude Code checks for marketplace updates automatically. To force an update:

```bash
/plugin marketplace update tenzoki-plugins
```

## Removing

```bash
# Remove a plugin
/plugin uninstall stilwerk@tenzoki-plugins

# Remove the entire marketplace
/plugin marketplace remove tenzoki-plugins
```

## Plugin development

Each plugin follows the standard Claude Code plugin structure:

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json      # Plugin manifest (required)
├── commands/             # Slash commands
├── skills/               # Agent skills
├── agents/               # Subagent definitions
├── hooks/                # Event handlers
└── README.md
```

For details on building plugins, see the [official plugin docs](https://code.claude.com/docs/en/plugins).

## License

See each plugin's directory for its respective license.