# Phase 5: Marketplace Configuration - Research

**Researched:** 2026-02-09
**Domain:** Claude Code Plugin Marketplace System
**Confidence:** HIGH

## Summary

Phase 5 rewrites the root marketplace.json to expose all 9 individual plugins under the `punk-skillz` marketplace name, deletes the root plugin.json (monolithic plugin artifact), and cleans up empty directory shells left behind by the Phase 1-4 plugin migrations.

This phase transforms the repository from a single monolithic plugin into a multi-plugin marketplace. The Claude Code plugin system has mature multi-plugin marketplace support, validated in Phase 1. Users will install individual plugins using `claude plugin install <plugin>@punk-skillz` syntax, with automatic slash command namespacing (`/<plugin>:<command>`).

**Primary recommendation:** Use `metadata.pluginRoot: "./plugins"` in marketplace.json to simplify plugin source entries. Validate with `claude plugin validate .` before committing. No install testing needed in this phase—structural validation only.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**Plugin naming & identity**
- Marketplace name (in marketplace.json): `punk-skillz`
- GitHub repo will be `punk-dev-robot/skillz` or similar (TBD, not this phase)
- Plugin names stay short, no prefix: `thinking-models`, `productivity`, `planning`, `debugging`, `ralph`, `expertise-ios`, `expertise-macos`, `expertise-n8n`, `extension-builder`
- Install syntax: `thinking-models@punk-skillz`
- Slash command namespacing is automatic: `/thinking-models:first-principles`
- Names must be kebab-case per Claude Code validation regex: `^[a-z][a-z0-9]*(-[a-z0-9]+)*$`

**Marketplace entry format**
- Descriptions match plugin.json descriptions (DRY, one source of truth) — tweaking deferred to later phases
- Minimal entries: name + source + description only. No category, tags, version, author, homepage in marketplace entries for now
- Use `metadata.pluginRoot: "./plugins"` so source entries are just the plugin name (e.g., `"source": "thinking-models"`)

**Root plugin transition**
- Replace marketplace.json entirely: rewrite to list all 9 individual plugins under `punk-skillz` marketplace name
- Delete root plugin.json — no root-level plugin, marketplace.json is the sole root artifact
- Clean up empty directory shells left behind by git mv: `commands/`, `skills/`, `agents/`, `docs/` at root level are empty and must be removed
- Root level after cleanup: `.claude-plugin/marketplace.json`, `plugins/`, `.planning/`, `README.md`, `LICENSE`, `.gitignore`

**Validation approach**
- Structural validation only: `claude plugin validate .` must pass
- Verify name consistency: script to check marketplace.json plugin name matches corresponding plugin.json name for all 9 entries
- No actual plugin installs — that's Phase 6's scope
- Current plugin.json names already match target names (no renames needed)

### Claude's Discretion

- Marketplace owner fields (name, email) — use current taches-cc-resources author info or adapt for punk branding
- Exact cleanup order (empty dirs first vs marketplace.json first)
- Whether to add `$schema` field referencing Anthropic's marketplace schema

### Deferred Ideas (OUT OF SCOPE)

- GitHub repo creation (`punk-dev-robot/skillz`) — not in scope for Phase 5, which works with current repo structure
- Marketplace entry enrichment (category, tags, homepage, version, author) — deferred to Phase 7 (Documentation Overhaul)
- Description tweaking for marketing/discoverability — deferred to Phase 7
- Including modified 3rd-party tools as a single curated plugin — future milestone beyond v1.0
</user_constraints>

## Standard Stack

### Core
| Library/Tool | Version | Purpose | Why Standard |
|--------------|---------|---------|--------------|
| Claude Code CLI | 2.1.37+ | Plugin validation, marketplace management | Official tooling, required for Claude Code plugins |
| marketplace.json | Schema per official docs | Marketplace catalog definition | Only supported marketplace format |
| plugin.json | Schema per official docs | Individual plugin manifests | Only supported plugin format |

### Supporting
| Tool | Version | Purpose | When to Use |
|------|---------|---------|-------------|
| jq | Any | JSON validation, manipulation | Scripting consistency checks |
| fd | Any | Finding empty directories | Cleanup verification |
| git | Any | Version control | Tracking structural changes |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| marketplace.json | Manual plugin distribution (no marketplace) | Lose centralized updates, discoverability, `plugin@marketplace` syntax |
| `metadata.pluginRoot` | Full relative paths in each entry | More verbose, harder to refactor directory structure |

**Installation:**
```bash
# Core tools are built into Claude Code CLI
# Supporting tools (standard on most systems):
# - jq: package manager (apt/brew/etc)
# - fd: package manager
# - git: package manager
```

## Architecture Patterns

### Recommended Marketplace Structure
```
taches-cc-resources/
├── .claude-plugin/
│   └── marketplace.json       # Marketplace catalog (ONLY manifest at root)
├── plugins/
│   ├── thinking-models/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   ├── commands/
│   │   └── agents/
│   ├── productivity/
│   ├── planning/
│   ├── debugging/
│   ├── ralph/
│   ├── expertise-ios/
│   ├── expertise-macos/
│   ├── expertise-n8n/
│   └── extension-builder/
├── .planning/
├── README.md
├── LICENSE
└── .gitignore
```

### Pattern 1: Minimal Marketplace Entry with pluginRoot

**What:** Use `metadata.pluginRoot` to avoid repeating `./plugins/` in every source entry

**When to use:** Multi-plugin marketplaces where all plugins live in a common directory

**Example:**
```json
{
  "name": "punk-skillz",
  "owner": {
    "name": "Lex Christopherson",
    "email": "lex@glittercowboy.com"
  },
  "metadata": {
    "pluginRoot": "./plugins"
  },
  "plugins": [
    {
      "name": "thinking-models",
      "source": "thinking-models",
      "description": "Mental models and research methodologies for structured analysis"
    },
    {
      "name": "productivity",
      "source": "productivity",
      "description": "Productivity commands and workflows"
    }
  ]
}
```

**Why this works:** Claude Code prepends `metadata.pluginRoot` to relative source paths, so `"source": "thinking-models"` resolves to `./plugins/thinking-models`

### Pattern 2: DRY Descriptions

**What:** Copy descriptions verbatim from plugin.json to marketplace.json entries

**When to use:** Always, unless marketplace needs different marketing copy (Phase 7 scope)

**Example:**
```bash
# Extract description from plugin.json
jq -r '.description' plugins/thinking-models/.claude-plugin/plugin.json

# Use in marketplace entry (same text)
{
  "name": "thinking-models",
  "source": "thinking-models",
  "description": "Mental models and research methodologies for structured analysis"
}
```

**Why:** Single source of truth prevents drift, reduces maintenance burden

### Pattern 3: Name Consistency Validation

**What:** Script to verify marketplace entry names match plugin.json names

**When to use:** After editing marketplace.json, before committing

**Example:**
```bash
# Verify each marketplace entry's name matches its plugin.json
for entry in $(jq -r '.plugins[].name' .claude-plugin/marketplace.json); do
  plugin_name=$(jq -r '.name' "plugins/$entry/.claude-plugin/plugin.json")
  if [ "$entry" != "$plugin_name" ]; then
    echo "ERROR: Marketplace entry '$entry' != plugin.json name '$plugin_name'"
    exit 1
  fi
done
echo "All names consistent"
```

### Anti-Patterns to Avoid

- **Including version/author/homepage in marketplace entries:** Deferred to Phase 7. Minimal entries only (name, source, description)
- **Absolute paths in source fields:** Always relative paths. Absolute paths fail when users clone the repo
- **Mixed root/nested plugin structure:** Either marketplace OR monolithic plugin at root, never both (causes conflicts)
- **Empty directories in git:** Clean up `commands/`, `skills/`, `agents/`, `docs/` shells—no functional purpose post-migration

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Marketplace catalog format | Custom JSON structure, YAML, TOML | Official marketplace.json schema | Only format Claude Code CLI understands |
| Plugin validation | Custom JSON validator, manual checks | `claude plugin validate .` | Catches schema violations, path issues, naming conflicts |
| Plugin name resolution | Custom `plugin:marketplace` syntax | Official `plugin@marketplace` syntax | Only supported install format (validated Phase 1) |
| Dependency management | `dependencies` field in plugin.json | Manual install instructions | Dependencies field unsupported, causes install failure (validated Phase 1) |
| Marketplace hosting during dev | Custom web server, complex setup | Local directory marketplace | `claude plugin marketplace add ./path` works perfectly for testing |

**Key insight:** Claude Code plugin system is opinionated by design. Following official schemas and CLI tooling prevents subtle compatibility issues. Phase 1 validation proved: trying to use undocumented features (dependencies) causes hard failures.

## Common Pitfalls

### Pitfall 1: Forgetting to Delete Root plugin.json

**What goes wrong:** Both marketplace.json and plugin.json exist at root, creating ambiguity. Users might install the monolithic plugin instead of individual plugins, breaking modular approach.

**Why it happens:** Root plugin.json is a leftover artifact from pre-migration structure. Easy to overlook since it's in `.claude-plugin/` directory.

**How to avoid:** Explicit deletion task in plan. Verify with `ls .claude-plugin/` showing only `marketplace.json`.

**Warning signs:**
- `claude plugin validate .` shows warnings about conflicting manifests
- Installing `taches-cc-resources@punk-skillz` succeeds (should fail—no monolithic plugin should exist)

### Pitfall 2: Source Path Resolution Without pluginRoot

**What goes wrong:** Source entries become verbose and error-prone: `"source": "./plugins/thinking-models"` repeated 9 times. If directory structure changes, must update all entries.

**Why it happens:** Not using `metadata.pluginRoot` feature, treating marketplace.json like a dumb list.

**How to avoid:** Always set `metadata.pluginRoot: "./plugins"` when all plugins live in common directory. Source entries become single names: `"source": "thinking-models"`.

**Warning signs:**
- Repetitive `./plugins/` prefix in every source entry
- Difficult to refactor directory structure (breaks all source paths)

### Pitfall 3: Description Drift Between plugin.json and marketplace.json

**What goes wrong:** Descriptions diverge over time. Marketplace shows outdated description, confusing users about plugin capabilities.

**Why it happens:** Editing plugin.json description without updating marketplace.json (or vice versa).

**How to avoid:**
- Script to copy descriptions from plugin.json to marketplace.json
- Clear comment in marketplace.json: "Descriptions synced from plugin.json, edit there first"
- Validation script that flags mismatches

**Warning signs:**
- User reports plugin doesn't do what marketplace description claims
- `git diff` shows description changes in plugin.json but not marketplace.json

### Pitfall 4: Name Regex Violation

**What goes wrong:** Plugin name fails validation: `Plugin name must match ^[a-z][a-z0-9]*(-[a-z0-9]+)*$`

**Why it happens:** Using underscores, uppercase, or leading numbers in plugin names.

**How to avoid:** All names kebab-case, lowercase, start with letter. Verify with regex check before adding to marketplace.json.

**Warning signs:**
- `claude plugin validate .` fails with name validation error
- Plugin installs fail with "invalid name" message

### Pitfall 5: Leaving Empty Directory Shells

**What goes wrong:** Empty `commands/`, `skills/`, `agents/`, `docs/` directories remain at root. Confuses developers about structure, wastes git metadata space, suggests incomplete migration.

**Why it happens:** `git mv` moves files but doesn't auto-delete empty parent directories. They persist in working tree.

**How to avoid:** Explicit cleanup task using `fd` or `find` to remove empty directories. Verify with `ls` showing only expected root items.

**Warning signs:**
- `fd -t d -d 1` shows unexpected directories
- Developers ask "where do new commands go?" (confusion about structure)

## Code Examples

Verified patterns from official sources:

### Minimal Marketplace.json with pluginRoot

**Source:** https://code.claude.com/docs/en/plugin-marketplaces (official docs)

```json
{
  "name": "punk-skillz",
  "owner": {
    "name": "Lex Christopherson",
    "email": "lex@glittercowboy.com"
  },
  "metadata": {
    "pluginRoot": "./plugins"
  },
  "plugins": [
    {
      "name": "thinking-models",
      "source": "thinking-models",
      "description": "Mental models and research methodologies for structured analysis"
    },
    {
      "name": "productivity",
      "source": "productivity",
      "description": "Productivity commands and workflows"
    },
    {
      "name": "planning",
      "source": "planning",
      "description": "GSD planning system and strategic thinking tools"
    },
    {
      "name": "debugging",
      "source": "debugging",
      "description": "Debugging workflows and diagnostic tools"
    },
    {
      "name": "ralph",
      "source": "ralph",
      "description": "RALPH - Refactoring Analysis and Large-scale Holistic Planning"
    },
    {
      "name": "expertise-ios",
      "source": "expertise-ios",
      "description": "iOS app development expertise pack with SwiftUI patterns, testing, and App Store deployment"
    },
    {
      "name": "expertise-macos",
      "source": "expertise-macos",
      "description": "macOS development expertise pack"
    },
    {
      "name": "expertise-n8n",
      "source": "expertise-n8n",
      "description": "n8n workflow automation expertise pack"
    },
    {
      "name": "extension-builder",
      "source": "extension-builder",
      "description": "Build and audit Claude Code extensions: skills, commands, subagents, hooks, and MCP servers"
    }
  ]
}
```

**Key details:**
- `metadata.pluginRoot` enables short source paths
- Owner fields required (name mandatory, email optional)
- Each entry: name (required), source (required), description (optional but recommended)
- No category, tags, version, author in entries (minimal approach per CONTEXT.md)

### Validation Command Usage

**Source:** https://code.claude.com/docs/en/plugins-reference (official docs)

```bash
# Validate marketplace structure
claude plugin validate .

# Expected output (success):
# ✔ Marketplace is valid

# Expected output (failure examples):
# ✘ Invalid JSON syntax: Unexpected token } in JSON at position 142
# ✘ Duplicate plugin name "thinking-models" found in marketplace
# ✘ plugins[0].source: Path traversal not allowed
```

**Usage notes:**
- Run from repository root (where `.claude-plugin/marketplace.json` exists)
- Validates JSON syntax, schema compliance, name uniqueness, path safety
- Exit code 0 = success, non-zero = validation failed

### Name Consistency Validation Script

**Pattern:** Custom validation for marketplace/plugin.json name matching

```bash
#!/bin/bash
# verify-names.sh - Check marketplace entries match plugin.json names

MARKETPLACE_FILE=".claude-plugin/marketplace.json"
PLUGINS_DIR="plugins"

echo "Verifying plugin name consistency..."

for entry_name in $(jq -r '.plugins[].name' "$MARKETPLACE_FILE"); do
  plugin_json="$PLUGINS_DIR/$entry_name/.claude-plugin/plugin.json"

  if [ ! -f "$plugin_json" ]; then
    echo "ERROR: Plugin directory not found for marketplace entry: $entry_name"
    exit 1
  fi

  plugin_name=$(jq -r '.name' "$plugin_json")

  if [ "$entry_name" != "$plugin_name" ]; then
    echo "ERROR: Name mismatch!"
    echo "  Marketplace entry: $entry_name"
    echo "  plugin.json name: $plugin_name"
    exit 1
  fi

  echo "  ✓ $entry_name"
done

echo "All $( jq '.plugins | length' "$MARKETPLACE_FILE" ) plugin names consistent"
```

**Why this pattern:** Claude Code doesn't auto-verify that marketplace entry names match the actual plugin.json names. This script catches human error before users encounter install failures.

### Empty Directory Cleanup

**Pattern:** Find and remove empty directories left by git mv

```bash
# Find empty directories at root level (excluding .git, .planning, plugins)
fd -t d -d 1 --exclude .git --exclude .planning --exclude plugins --exclude .claude-plugin . | while read dir; do
  if [ -z "$(ls -A "$dir")" ]; then
    echo "Removing empty directory: $dir"
    rm -rf "$dir"
  fi
done

# Verify cleanup
echo "Remaining root directories:"
fd -t d -d 1 --exclude .git .
# Expected: .claude-plugin, .planning, plugins only
```

**Why this approach:** `fd` is faster than `find`, handles empty directory detection cleanly. Explicit exclusions prevent accidental deletion of important directories.

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Monolithic plugin at root | Multi-plugin marketplace | Claude Code 2.x (2024+) | Individual plugin installation, better modularity |
| `marketplace:plugin` syntax | `plugin@marketplace` syntax | Claude Code 2.x | More familiar to npm/GitHub users |
| Inline manifests only | marketplace.json OR local add | Claude Code 2.x | Local testing without GitHub hosting |
| Manual dependency management | No dependency support | Never existed | Must document install order manually |

**Deprecated/outdated:**
- Root-level monolithic plugin.json in marketplace repos: Now use marketplace.json instead, list individual plugins
- `dependencies` field in plugin.json: Never implemented, causes validation failure (confirmed Phase 1)
- `commands/` as default location: Still works but `skills/` with SKILL.md is preferred for new skills (legacy support maintained)

## Open Questions

1. **Should marketplace.json include a `$schema` field?**
   - What we know: Official docs don't show `$schema` in examples, but JSON Schema best practice includes it
   - What's unclear: Whether Anthropic provides a canonical schema URL for validation
   - Recommendation: Omit for now (Claude's discretion area). Add if official schema URL discovered or if IDE validation needed

2. **Optimal cleanup order: directories first or marketplace.json first?**
   - What we know: Both orders are functionally safe (independent operations)
   - What's unclear: Whether validation behaves differently with empty dirs present
   - Recommendation: Empty directories first (cleaner validation output, no dir-related warnings)

3. **Should descriptions be synced automatically or manually verified?**
   - What we know: Descriptions must match plugin.json (DRY principle per CONTEXT.md)
   - What's unclear: Whether to script auto-sync or use manual verification
   - Recommendation: Manual copy in Phase 5 (one-time operation), consider auto-sync tooling in Phase 7 (documentation overhaul)

## Sources

### Primary (HIGH confidence)
- Official Plugin Marketplaces Documentation - https://code.claude.com/docs/en/plugin-marketplaces - Complete marketplace.json schema, all fields explained
- Official Plugins Reference - https://code.claude.com/docs/en/plugins-reference - Plugin manifest schema, validation commands, path behavior
- Phase 1 Validation Results - `.planning/phases/01-multi-plugin-validation/01-VALIDATION-RESULTS.md` - Real validation of multi-plugin marketplace, dependency support, install syntax

### Secondary (MEDIUM confidence)
- Current repository structure inspection - Verified 9 plugins exist with correct names matching CONTEXT.md decisions

### Tertiary (LOW confidence)
- None (all findings verified through official docs or direct testing)

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH - Official Claude Code docs define exact schemas, CLI commands verified locally
- Architecture: HIGH - Patterns extracted from official docs examples, validated against Phase 1 test results
- Pitfalls: HIGH - Derived from official troubleshooting sections + Phase 1 lessons learned (dependencies, syntax)

**Research date:** 2026-02-09
**Valid until:** 2026-04-09 (60 days - stable, mature plugin system unlikely to change significantly)
