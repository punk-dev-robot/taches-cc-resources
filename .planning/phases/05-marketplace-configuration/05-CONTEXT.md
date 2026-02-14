# Phase 5: Marketplace Configuration - Context

**Gathered:** 2026-02-09
**Status:** Ready for planning

<domain>
## Phase Boundary

Wire up all 9 existing plugin directories into a root marketplace.json so they are discoverable and installable via `claude plugin install <name>@punk-skillz`. Clean up the root-level monolithic plugin artifacts. Validate structural correctness. Actual install testing is Phase 6.

</domain>

<decisions>
## Implementation Decisions

### Plugin naming & identity
- Marketplace name (in marketplace.json): `punk-skillz`
- GitHub repo will be `punk-dev-robot/skillz` or similar (TBD, not this phase)
- Plugin names stay short, no prefix: `thinking-models`, `productivity`, `planning`, `debugging`, `ralph`, `expertise-ios`, `expertise-macos`, `expertise-n8n`, `extension-builder`
- Install syntax: `thinking-models@punk-skillz`
- Slash command namespacing is automatic: `/thinking-models:first-principles`
- Names must be kebab-case per Claude Code validation regex: `^[a-z][a-z0-9]*(-[a-z0-9]+)*$`

### Marketplace entry format
- Descriptions match plugin.json descriptions (DRY, one source of truth) — tweaking deferred to later phases
- Minimal entries: name + source + description only. No category, tags, version, author, homepage in marketplace entries for now
- Use `metadata.pluginRoot: "./plugins"` so source entries are just the plugin name (e.g., `"source": "thinking-models"`)

### Root plugin transition
- Replace marketplace.json entirely: rewrite to list all 9 individual plugins under `punk-skillz` marketplace name
- Delete root plugin.json — no root-level plugin, marketplace.json is the sole root artifact
- Clean up empty directory shells left behind by git mv: `commands/`, `skills/`, `agents/`, `docs/` at root level are empty and must be removed
- Root level after cleanup: `.claude-plugin/marketplace.json`, `plugins/`, `.planning/`, `README.md`, `LICENSE`, `.gitignore`

### Validation approach
- Structural validation only: `claude plugin validate .` must pass
- Verify name consistency: script to check marketplace.json plugin name matches corresponding plugin.json name for all 9 entries
- No actual plugin installs — that's Phase 6's scope
- Current plugin.json names already match target names (no renames needed)

### Claude's Discretion
- Marketplace owner fields (name, email) — use current taches-cc-resources author info or adapt for punk branding
- Exact cleanup order (empty dirs first vs marketplace.json first)
- Whether to add `$schema` field referencing Anthropic's marketplace schema

</decisions>

<specifics>
## Specific Ideas

- "punk-skillz" marketplace name — branding choice by user, marketplace will eventually live in a dedicated GitHub org
- User wants this to eventually include favourite 3rd party commands/skills/MCPs/plugins modified for personal workflow, with better opinionated integration
- Phase 1 validation results confirm: `plugin@marketplace` is the only working install syntax, no dependency resolution exists, local directory marketplaces work perfectly
- The docs show `metadata.pluginRoot` is a supported shorthand — use it for cleaner source entries

</specifics>

<deferred>
## Deferred Ideas

- GitHub repo creation (`punk-dev-robot/skillz`) — not in scope for Phase 5, which works with current repo structure
- Marketplace entry enrichment (category, tags, homepage, version, author) — deferred to Phase 7 (Documentation Overhaul)
- Description tweaking for marketing/discoverability — deferred to Phase 7
- Including modified 3rd-party tools as a single curated plugin — future milestone beyond v1.0

</deferred>

---

*Phase: 05-marketplace-configuration*
*Context gathered: 2026-02-09*
