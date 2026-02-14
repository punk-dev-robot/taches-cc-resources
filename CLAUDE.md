# punk-skillz

Personal Claude Code plugin collection. Plugins are vendored, tweaked, and composed here.

## Structure

```
.claude-plugin/marketplace.json   # marketplace manifest — lists all installable plugins
plugins/<name>/                   # each plugin is a self-contained directory
  .claude-plugin/plugin.json      # plugin metadata (name, author, attribution)
  commands/                       # slash commands (markdown files)
  skills/                         # skills (directories with instruction files)
```

## Attribution

Vendored plugins must retain original author credit in their `plugin.json`:

```json
"author": { "name": "...", "email": "..." },
"homepage": "<original repo URL>",
"repository": "<original repo URL>"
```

The marketplace.json reflects this repo's identity. Individual plugin.json files credit the original creator.

## Current plugins

- `thinking-models` — mental models and research frameworks (vendored from glittercowboy/taches-cc-resources)
- `debugging` — hypothesis-driven debugging skill (vendored from glittercowboy/taches-cc-resources)
