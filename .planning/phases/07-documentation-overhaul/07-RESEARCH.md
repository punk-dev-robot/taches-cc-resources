# Phase 7: Documentation Overhaul - Research

**Researched:** 2026-02-10
**Domain:** Technical documentation for modular CLI plugin systems
**Confidence:** HIGH

## Summary

Phase 7 requires rewriting documentation to explain the new modular plugin architecture, provide per-plugin install commands, and update all cross-references that broke during restructuring. The domain is **technical documentation patterns for plugin-based CLI tools**, specifically how established ecosystems (kubectl/Krew, Helm) present modular plugin systems to users.

**Key findings:**
1. Plugin marketplaces use **structured tables** showing plugin name, description, and install command side-by-side
2. Documentation follows **progressive disclosure**: conceptual overview → install options → individual plugins → advanced usage
3. **Dual installation paths** are standard: install-all convenience vs. selective installation flexibility
4. Cross-references in modular systems require **relative path awareness** (paths changed during restructuring)
5. Plugin descriptions should be **outcome-focused** ("what you get") not implementation-focused ("how it works")

**Primary recommendation:** Structure README with clear sections: (1) Quick Start showing both install-all and selective paths, (2) Plugin table with name/description/install command/contents, (3) Updated command/skill listings organized by plugin, (4) Fix broken cross-references in skill READMEs.

## Standard Stack

### Core Technologies

| Library/Tool | Version | Purpose | Why Standard |
|--------------|---------|---------|--------------|
| Markdown | CommonMark | Documentation format | Universal, GitHub-rendered, simple |
| JSON | RFC 8259 | Plugin metadata (marketplace.json, plugin.json) | Required by Claude Code plugin system |
| Relative links | - | Cross-references | Preserve navigation after restructuring |
| Tables | GitHub Flavored Markdown | Plugin listings, command inventories | Scannable, structured data presentation |

### Documentation Tools

| Tool | Purpose | When to Use |
|------|---------|-------------|
| `jq` | Extract plugin metadata from JSON | Generating accurate plugin tables |
| `fd` | Count resources per plugin | Verifying "what's included" claims |
| Link checkers (manual) | Validate cross-references | After restructuring, before push |

### Installation

All tools available in base system. No new dependencies required.

## Architecture Patterns

### Recommended Documentation Structure

```
README.md
├── Philosophy (unchanged)
├── Quick Start
│   ├── Install All (backwards compatible)
│   └── Install Selectively (NEW - core value)
├── Plugin Table (NEW)
│   ├── Plugin name
│   ├── Description
│   ├── Install command
│   └── Contents summary
├── Commands Section
│   ├── Organized by plugin (NEW)
│   └── Links to plugin-relative paths (UPDATED)
├── Skills Section
│   ├── Organized by plugin (NEW)
│   └── Links to plugin-relative paths (UPDATED)
└── Agents Section (unchanged - all in extension-builder)
```

### Pattern 1: Plugin Table with Install Commands

**What:** Structured table showing all available plugins with install commands and content summaries

**When to use:** Essential for modular plugin systems where users need to understand what each plugin provides

**Example (verified against kubectl/Krew pattern):**

```markdown
## Available Plugins

| Plugin | Description | Install | Contents |
|--------|-------------|---------|----------|
| thinking-models | Mental models and research methodologies | `claude plugin install thinking-models@punk-skillz` | 12 `/consider:*` commands, 8 `/research:*` commands |
| productivity | Todo management and context tools | `claude plugin install productivity@punk-skillz` | 6 commands (todos, whats-next, meta-prompting) |
```

**Pattern rationale:** Users can scan vertically (all plugins) or horizontally (everything about one plugin). Install command is immediately actionable.

### Pattern 2: Dual Installation Paths

**What:** Present both "install everything" and "install selectively" with equal prominence

**When to use:** When backwards compatibility matters but modular architecture is the new core value

**Example:**

```markdown
## Installation

### Install All Plugins (Backwards Compatible)

For full functionality (27 commands + 9 skills + 3 agents):

```bash
# Coming soon: Meta-plugin installation
# For now, install all plugins individually (see Plugin Table below)
```

### Install Selectively (Recommended)

Choose only the plugins you need:

```bash
claude plugin install <plugin-name>@punk-skillz
```

See [Available Plugins](#available-plugins) table for all options.
```

**Key insight:** Present selective install as "recommended" to guide users toward the modular value proposition, but maintain backwards-compatible path for existing users.

### Pattern 3: Plugin-Relative Cross-References

**What:** Update all internal links to use relative paths from root README to plugin subdirectories

**When to use:** After restructuring monolithic plugin into modular architecture

**Before restructuring:**
```markdown
- [`/create-plan`](./commands/create-plan.md)
- [create-plans README](./skills/create-plans/README.md)
```

**After restructuring:**
```markdown
- [`/create-plan`](./plugins/planning/commands/create-plan.md)
- [create-plans README](./plugins/planning/skills/create-plans/README.md)
```

**Pattern rationale:** Root README stayed at repo root, but resources moved into `plugins/*/` subdirectories. All relative links from README must be updated.

### Pattern 4: Description Style (Outcome-Focused)

**What:** Plugin descriptions focus on user outcomes ("what you get") not implementation details

**When to use:** Plugin tables, marketplace.json descriptions, quick reference

**Examples from current marketplace.json:**

✅ **Good (outcome-focused):**
- "Todo management, context handoffs, meta-prompting, and interactive questioning tools"
- "Expert debugging skill with hypothesis-driven investigation methodology"
- "Build and audit Claude Code extensions: skills, commands, subagents, hooks, and MCP servers"

❌ **Avoid (implementation-focused):**
- "Contains todo commands and related skills"
- "Debugging workflow implementation"
- "Extension creation and validation tooling"

**Pattern rationale:** Users scan descriptions to answer "do I need this?" Outcome language (what problems it solves) is more actionable than technical descriptions.

### Anti-Patterns to Avoid

- **Assuming paths:** Don't assume resources are at old monolithic paths (e.g., `./commands/` when they're now at `./plugins/*/commands/`)
- **Link rot:** Don't leave broken links in skill READMEs that reference moved or deleted resources
- **Installation confusion:** Don't present only one installation method; show both all-in-one and selective
- **Description inconsistency:** Marketplace.json and README must have identical plugin descriptions
- **Missing plugin table:** Don't force users to read entire README to discover what plugins exist

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Link validation | Manual clicking through all links | `markdown-link-check` or similar tool | 39 commands + 9 skills = many cross-references to verify |
| Plugin inventory | Manual counting of commands/skills | `fd` + shell script | Source of truth is filesystem, not manual tracking |
| Plugin descriptions | Duplicate text between marketplace.json and README | Extract from marketplace.json with `jq` | Single source of truth prevents drift |
| Install command format | Hardcode each command | Template with plugin name variable | Reduces copy-paste errors, easier to update if syntax changes |

**Key insight:** Documentation about modular systems tends to have repetitive structured data (plugin tables, install commands). Generate from source of truth (marketplace.json, filesystem) rather than maintaining duplicate information.

## Common Pitfalls

### Pitfall 1: Broken Cross-References After Restructuring

**What goes wrong:** Root README links to `./commands/create-plan.md` but file now lives at `./plugins/planning/commands/create-plan.md`. Links break after restructuring.

**Why it happens:** Monolithic structure had all resources at predictable paths from root. Modular structure introduces plugin subdirectories. Easy to miss updating all cross-references.

**How to avoid:**
1. **Search all links before updating:** `grep -r '\](\./' README.md` to find all relative links
2. **Update systematically:** Commands section, Skills section, anywhere that references moved files
3. **Validate after update:** Click through or use link checker tool
4. **Check skill READMEs too:** Not just root README - skills may cross-reference each other

**Warning signs:**
- 404 when clicking links in GitHub preview
- User reports "README says command X but can't find it"
- Broken links in rendered documentation

### Pitfall 2: Description Drift Between marketplace.json and README

**What goes wrong:** Update plugin description in marketplace.json but forget to update README plugin table (or vice versa). Users see conflicting information.

**Why it happens:** Same information maintained in two places. No automated sync mechanism.

**How to avoid:**
1. **Designate marketplace.json as source of truth** for plugin descriptions
2. **Extract during README update:** Use `jq` to pull descriptions when building plugin table
3. **Document the pattern:** Add comment in README indicating descriptions come from marketplace.json
4. **Manual verification:** Side-by-side comparison before committing

**Warning signs:**
- README says "planning plugin includes X" but marketplace.json says "Y"
- User confusion about what's included in a plugin
- Descriptions use different terminology

### Pitfall 3: Install Command Namespace Confusion

**What goes wrong:** Documentation shows install command as `claude plugin install thinking-models` but correct syntax requires marketplace identifier: `thinking-models@punk-skillz`.

**Why it happens:** Multiple syntaxes exist (`plugin@marketplace`, `plugin@github-user/repo`). Phase 6 testing revealed namespace required for local marketplace.

**How to avoid:**
1. **Use full syntax everywhere:** Always show `<plugin>@<marketplace>` format
2. **Verify with actual install:** Test each documented command in clean environment
3. **Explain marketplace concept:** Brief note that `punk-skillz` is the marketplace identifier (from marketplace.json `name` field)

**Warning signs:**
- Install commands fail with "plugin not found"
- Users report "documentation doesn't match actual behavior"
- Inconsistent command format across README sections

### Pitfall 4: "What's Included" Inaccuracy

**What goes wrong:** README claims "12 thinking model commands" but actual count is different due to restructuring changes.

**Why it happens:** Manually counted during initial documentation, never updated after file moves or additions.

**How to avoid:**
1. **Count from filesystem:** Use `fd` to count actual command files per plugin
2. **Document the counting method:** Include script/command used for verification
3. **Spot-check during review:** Verify at least one plugin's count manually

**Warning signs:**
- README says "27 commands total" but Phase 6 testing shows different number
- Plugin content claims don't match directory listings
- User reports "documentation says X commands but I only see Y"

### Pitfall 5: Ignoring Command Namespacing in Documentation

**What goes wrong:** README lists command as `/audit-skill` but Phase 6 revealed commands are namespaced: `/extension-builder:audit-skill`.

**Why it happens:** Original monolithic plugin had no namespacing. Modular structure introduced plugin prefixes.

**How to avoid:**
1. **Test in installed environment:** Install each plugin and verify actual command names with `claude help`
2. **Update command listings:** Add plugin prefix where applicable
3. **Explain namespacing pattern:** Brief note about how command names work in multi-plugin environment

**Warning signs:**
- Users report "command not found" when using documented names
- Tab completion shows different command names than documentation
- Command invocation doesn't match README examples

## Code Examples

### Example 1: Generate Plugin Table from marketplace.json

```bash
# Source: Verified pattern from Phase 6 testing
# Extract plugin data from marketplace.json and format as markdown table

cat .claude-plugin/marketplace.json | jq -r '
  .plugins[] |
  "| \(.name) | \(.description) | `claude plugin install \(.name)@punk-skillz` |"
'
```

**Output format:**
```
| thinking-models | Mental models and research methodologies | `claude plugin install thinking-models@punk-skillz` |
| productivity | Todo management, context handoffs, meta-prompting | `claude plugin install productivity@punk-skillz` |
```

### Example 2: Count Resources Per Plugin

```bash
# Source: Research methodology used in this phase
# Verify command counts per plugin

for plugin_dir in plugins/*/; do
  plugin=$(basename "$plugin_dir")
  commands=$(fd -t f -e md . "$plugin_dir/commands" 2>/dev/null | wc -l)
  skills=$(fd -t d . "$plugin_dir/skills" -d 1 2>/dev/null | wc -l)
  echo "| $plugin | $commands commands | $skills skills |"
done
```

### Example 3: Find All Relative Links in README

```bash
# Source: Pitfall prevention pattern
# Locate all relative links that might be broken after restructuring

grep -n '\](\./[^h]' README.md | grep -v 'http'
```

**What to check:**
- Links starting with `./commands/` → should be `./plugins/*/commands/`
- Links starting with `./skills/` → should be `./plugins/*/skills/`
- Links starting with `./agents/` → should be `./plugins/extension-builder/agents/`

### Example 4: Verify Marketplace Description Matches README

```bash
# Source: Anti-drift pattern
# Extract marketplace description and compare to README content

PLUGIN="thinking-models"
MARKETPLACE_DESC=$(jq -r ".plugins[] | select(.name==\"$PLUGIN\") | .description" .claude-plugin/marketplace.json)
README_DESC=$(grep "| $PLUGIN |" README.md | cut -d'|' -f3 | xargs)

echo "Marketplace: $MARKETPLACE_DESC"
echo "README:      $README_DESC"
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Single install command in README | Dual paths (all vs. selective) with plugin table | 2024-2025 (kubectl/Krew pattern) | Users can install only what they need |
| Flat command list | Grouped by plugin/category | Established pattern (npm, kubectl) | Easier to understand modular architecture |
| Manual plugin inventory | Generated from metadata/filesystem | Modern documentation practice | Reduces maintenance burden, prevents drift |
| Installation as secondary concern | Installation as primary README section | Recent shift (plugin ecosystems) | Reduces friction, improves onboarding |

**Deprecated/outdated:**
- **Monolithic "install everything" as only option:** Modern plugin systems present modular installation as primary path
- **Unstructured command listings:** Tables and categorization are standard for 10+ items
- **Static documentation:** Generated sections from source of truth (marketplace.json, filesystem) reduce errors

## Current State Analysis

### Existing Documentation Status

| Artifact | Current State | Issues to Address |
|----------|---------------|-------------------|
| Root README | Explains monolithic install | Missing plugin table, selective install instructions, plugin-relative paths |
| marketplace.json | 9 plugins with descriptions | Descriptions are accurate but not surfaced in README |
| Command links | Point to `./commands/` paths | Need update to `./plugins/*/commands/` |
| Skill links | Point to `./skills/` paths | Need update to `./plugins/*/skills/` |
| Skill READMEs | 3 skills have detailed READMEs | May contain broken cross-references (e.g., `create-meta-prompts` references `../../prompts/`) |

### Broken Cross-References Found

From grep analysis:

1. **Root README → Commands:** 27 command links need path updates from `./commands/` to `./plugins/*/commands/`
2. **Root README → Skills:** 9 skill links need path updates from `./skills/` to `./plugins/*/skills/`
3. **create-meta-prompts README:** References `../../prompts/meta-prompting/` which doesn't exist in new structure
4. **Root README → Agents:** 3 agent links may need verification (should all be in `./plugins/extension-builder/agents/`)

### Plugin Content Inventory

Verified counts from Phase 7 research:

| Plugin | Commands | Skills | Agents | Notes |
|--------|----------|--------|--------|-------|
| thinking-models | 20 | 0 | 0 | 12 `/consider:*` + 8 `/research:*` |
| productivity | 6 | 0 | 0 | todos, whats-next, meta-prompting |
| planning | 2 | 1 | 0 | create-plans skill + wrapper commands |
| debugging | 1 | 1 | 0 | debug-like-expert skill + wrapper |
| ralph | 1 | 1 | 0 | setup-ralph skill + wrapper |
| expertise-ios | 0 | 1 | 0 | Domain expertise pack |
| expertise-macos | 0 | 1 | 0 | Domain expertise pack |
| expertise-n8n | 0 | 0 | 0 | Specification only, not implemented |
| extension-builder | 9 | 6 | 3 | Full extension creation suite |

**Total:** 39 commands, 11 skills, 3 agents

### Plugin Descriptions (from marketplace.json)

✅ All descriptions in marketplace.json are outcome-focused and accurate. Can be used directly in README plugin table.

## Documentation Requirements Mapping

Phase 7 requirements from REQUIREMENTS.md:

### DOCS-01: Root README updated to explain modular plugin structure and per-plugin install commands

**What this means:**
- Add "Architecture Overview" or "About Plugins" section explaining the modular structure
- Replace single install command with dual-path installation section
- Add plugin table with per-plugin install commands

**Verification:**
- README has dedicated section explaining plugin architecture
- Each plugin has documented install command in format `claude plugin install <name>@punk-skillz`
- Both "install all" and "install selectively" paths are documented

### DOCS-02: Each plugin entry in marketplace.json has clear, accurate description

**What this means:**
- Verify all 9 plugin descriptions in marketplace.json are outcome-focused
- Check for consistency with actual plugin contents
- Ensure descriptions help users decide which plugins to install

**Current status:** ✅ Already satisfied - all marketplace.json descriptions reviewed and confirmed accurate during research

**Verification:**
- All 9 plugins have non-empty description fields
- Descriptions are outcome-focused (verified during research)
- No technical jargon that obscures value proposition

### DOCS-03: README includes table showing all plugins with their contents and install commands

**What this means:**
- Structured table format (not prose)
- Columns: Plugin name, Description, Install command, Contents summary
- Located prominently in README (before detailed command/skill listings)

**Verification:**
- Table exists with all 9 plugins
- Install commands use verified syntax: `<plugin>@<marketplace>`
- Contents column accurately reflects command/skill counts from filesystem

## Open Questions

### Question 1: Meta-Plugin Installation

**What we know:** Phase 6 testing installed all 9 plugins individually. Original plan included meta-plugin (`taches-cc-resources`) that installs all dependencies.

**What's unclear:** Does marketplace.json currently define a meta-plugin entry, or was this deferred?

**Impact on documentation:** If meta-plugin exists, can document "Install All" as single command. If not, must document as "install each plugin individually."

**Recommendation:** Check marketplace.json for meta-plugin entry. If absent, document current state (individual installs) with note that meta-plugin is planned. Update when meta-plugin is implemented.

### Question 2: Command Namespacing in Examples

**What we know:** Phase 6 found commands are namespaced with plugin prefix (e.g., `/extension-builder:audit-skill`).

**What's unclear:** Should README examples use full namespaced commands or bare command names? Trade-off between accuracy and readability.

**Impact on documentation:** Affects all command listings and examples in README.

**Recommendation:** Use bare command names in listings for readability, add single note explaining namespacing pattern: "Commands are namespaced with plugin name. Example: `/extension-builder:audit-skill`"

### Question 3: Broken Reference in create-meta-prompts README

**What we know:** `plugins/extension-builder/skills/create-meta-prompts/README.md` references `../../prompts/meta-prompting/` which doesn't exist.

**What's unclear:** Was this directory deleted during restructuring? Should reference point to productivity plugin commands instead?

**Impact on documentation:** Broken link in skill README, may confuse users.

**Recommendation:** During PLAN execution, investigate what `prompts/meta-prompting/` was, determine correct reference (likely `/create-prompt` and `/run-prompt` commands in productivity plugin), update cross-reference.

### Question 4: Installation Section Messaging

**What we know:** Modular architecture is the core value proposition. Backwards compatibility (install all) is also important.

**What's unclear:** Should documentation emphasize "install selectively" (new way) or "install all" (backwards compatible) as the recommended approach?

**Impact on documentation:** Affects positioning, order of presentation, and tone of installation section.

**Recommendation:** Present both equally but position selective as "Recommended" to guide users toward modular value while maintaining accessible path for users who want everything. This aligns with Phase 6 validation that modular architecture delivers on its core value.

## Sources

### Primary (HIGH confidence)

- **kubectl plugin documentation** (https://kubernetes.io/docs/tasks/extend-kubectl/kubectl-plugins/) - Plugin system architecture patterns, naming conventions, installation workflows [Accessed 2026-02-10]
- **Krew plugin index** (https://krew.sigs.k8s.io/plugins/) - Plugin listing patterns, description style, structured presentation [Referenced 2026-02-10]
- **Phase 6 Verification Results** (.planning/phases/06-selective-installation-testing/06-VERIFICATION.md) - Command namespacing discovery, install syntax validation, plugin coexistence testing
- **Current marketplace.json** (.claude-plugin/marketplace.json) - Plugin descriptions, source paths, metadata
- **Current README.md** (root) - Existing documentation structure, cross-reference patterns
- **Filesystem analysis** (via fd + grep) - Actual command/skill counts per plugin, broken cross-references

### Secondary (MEDIUM confidence)

- **Helm plugin documentation patterns** (https://helm.sh/docs/helm/helm_plugin/) - Plugin metadata, installation patterns [Referenced 2026-02-10]
- **PROJECT.md and REQUIREMENTS.md** (.planning/) - Phase goals, success criteria, requirements mapping

### Tertiary (LOW confidence)

- None - all findings verified with primary sources

## Metadata

**Confidence breakdown:**
- Plugin table structure: HIGH - verified pattern from kubectl/Krew, confirmed applicable via Phase 6 testing
- Install command syntax: HIGH - validated in Phase 6, syntax confirmed working
- Cross-reference updates needed: HIGH - grep analysis identified specific broken links
- Description quality: HIGH - all marketplace.json descriptions reviewed and confirmed accurate
- Plugin content counts: HIGH - counted via fd from filesystem
- Meta-plugin status: LOW - requires verification of marketplace.json intent

**Research date:** 2026-02-10
**Valid until:** ~30 days (documentation patterns are stable; specific counts may change if plugins modified)

**Key uncertainties:**
1. Meta-plugin installation path (requires marketplace.json verification)
2. Preferred command namespacing display format (readability vs. accuracy trade-off)
3. Broken reference resolution in create-meta-prompts README (requires investigation)

**Research complete.** Planner has sufficient information to create detailed PLAN.md files for documentation overhaul tasks.
