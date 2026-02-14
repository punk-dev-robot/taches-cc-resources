# Phase 1: Multi-Plugin Validation - Research

**Researched:** 2026-02-09
**Domain:** Claude Code Plugin Marketplace System
**Confidence:** MEDIUM

## Summary

Claude Code's marketplace system DOES support multiple plugins from a single repository. This is a verified, documented, and actively used pattern (the official `anthropics/claude-plugins-official` repository contains 28 plugins). The `marketplace.json` file contains a `plugins[]` array where each entry defines a plugin with its `name` and `source` path.

The naming convention for installing individual plugins from a marketplace is `plugin-name@marketplace-name`, not colon-separated (`taches:plugin-name`). Plugin dependencies are NOT currently supported - this is an open feature request (GitHub issue #9444) with active community discussion.

**Primary recommendation:** Build a test repository with 2-3 minimal dummy plugins defined in `marketplace.json`, test installation syntax, and document the actual behavior. The meta-plugin approach via dependencies will NOT work with current Claude Code (v2.1.37) - this phase will need to pivot to testing what IS supported.

<user_constraints>
## User Constraints (from CONTEXT.md)

### In Scope (Validation Boundaries)
- Validate that Claude Code's `marketplace.json` supports multiple plugin entries from a single repository
- Test individual plugin install syntax (colon-based naming: `taches:plugin-name`)
- Test meta-plugin with dependencies that installs all sub-plugins in one command
- Document actual vs expected behavior with logs/output as evidence

### Out of Scope
- Restructuring the real taches-cc-resources plugin
- Creating production plugin manifests
- Any changes to existing commands, skills, or agents
- Performance or UX considerations - this is a binary works/doesn't-work validation

### Requirements to Validate
- VALD-01: Multi-plugin marketplace.json installs individual plugins correctly from a single repo
- VALD-02: Plugin name format (taches:plugin-name or alternative) works with `claude plugin install`
- VALD-03: Meta-plugin installs all sub-plugins in a single command

### Key Questions to Answer
1. Does `marketplace.json` with multiple `plugins[]` entries work at all? **YES - verified in official docs**
2. What is the exact install syntax for individual plugins? **`plugin-name@marketplace-name`**
3. Does colon-separated naming work? **NO - must test to confirm**
4. Can a meta-plugin declare dependencies? **NO - not supported yet**
5. What happens when you install a meta-plugin? **Dependencies don't exist, so won't auto-install**
6. What does `claude plugin list` show after install? **TBD - needs testing**
</user_constraints>

## Standard Stack

### Core Tools

| Library/Tool | Version | Purpose | Why Standard |
|--------------|---------|---------|--------------|
| Claude Code CLI | 2.1.37 | Plugin management and validation | Official Anthropic CLI for plugin operations |
| `.claude-plugin/marketplace.json` | N/A | Marketplace catalog definition | Official format defined in docs |
| `.claude-plugin/plugin.json` | N/A | Individual plugin manifest | Required for each plugin |

### Installation Commands

```bash
# Validate marketplace structure
claude plugin validate .

# Add marketplace from GitHub
claude plugin marketplace add owner/repo

# Add marketplace from local path
claude plugin marketplace add ./path/to/marketplace

# Install specific plugin from marketplace
claude plugin install plugin-name@marketplace-name

# List installed plugins
claude plugin list

# Update marketplace catalog
claude plugin marketplace update
```

### Marketplace.json Schema

**Minimum required fields:**

```json
{
  "name": "marketplace-name",
  "owner": {
    "name": "Owner Name"
  },
  "plugins": [
    {
      "name": "plugin-name",
      "source": "./path/to/plugin"
    }
  ]
}
```

**Multi-plugin example (from official docs):**

```json
{
  "name": "company-tools",
  "owner": {
    "name": "DevTools Team",
    "email": "devtools@example.com"
  },
  "plugins": [
    {
      "name": "code-formatter",
      "source": "./plugins/formatter",
      "description": "Automatic code formatting on save",
      "version": "2.1.0"
    },
    {
      "name": "deployment-tools",
      "source": {
        "source": "github",
        "repo": "company/deploy-plugin"
      },
      "description": "Deployment automation tools"
    }
  ]
}
```

### Plugin Source Types

| Source Type | Format | Use Case |
|-------------|--------|----------|
| Relative path | `"./plugins/plugin-name"` | Plugins in same repository |
| GitHub repo | `{"source": "github", "repo": "owner/repo"}` | External plugin repositories |
| Git URL | `{"source": "url", "url": "https://..."}` | GitLab, Bitbucket, self-hosted |

## Architecture Patterns

### Recommended Test Repository Structure

```
test-marketplace/
├── .claude-plugin/
│   └── marketplace.json        # Defines all plugins
├── plugins/
│   ├── plugin-a/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json     # Plugin A manifest
│   │   └── commands/
│   │       └── test-a.md       # Minimal command: echo "hello from A"
│   ├── plugin-b/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json     # Plugin B manifest
│   │   └── commands/
│   │       └── test-b.md       # Minimal command: echo "hello from B"
│   └── meta-plugin/
│       ├── .claude-plugin/
│       │   └── plugin.json     # Attempt dependency declaration
│       └── README.md           # Document dependency test
└── README.md                   # Test documentation
```

### Pattern 1: Multiple Independent Plugins

**What:** Multiple plugins defined in single marketplace, each independently installable
**When to use:** Standard multi-plugin repository pattern (verified working)
**Example:**

```json
// marketplace.json
{
  "name": "test-marketplace",
  "owner": {"name": "Test"},
  "plugins": [
    {"name": "plugin-a", "source": "./plugins/plugin-a"},
    {"name": "plugin-b", "source": "./plugins/plugin-b"}
  ]
}
```

**Installation:**
```bash
claude plugin marketplace add ./test-marketplace
claude plugin install plugin-a@test-marketplace
claude plugin install plugin-b@test-marketplace
```

### Pattern 2: Attempted Meta-Plugin with Dependencies

**What:** Plugin that declares dependencies on other plugins in same marketplace
**When to use:** NOT SUPPORTED - this pattern will fail
**Status:** Feature request (GitHub issue #9444, open since 2025-10-12)

**Attempted syntax (from issue discussion):**

```json
// plugin.json for meta-plugin
{
  "name": "meta-plugin",
  "version": "1.0.0",
  "dependencies": {
    "plugin-a": "^1.0.0",
    "plugin-b": "^1.0.0"
  }
}
```

**Expected behavior:** Installing meta-plugin would auto-install plugin-a and plugin-b
**Actual behavior:** `dependencies` field not recognized, plugins not installed
**Evidence needed:** Test to confirm and capture error messages

### Pattern 3: Shared Resources via Path Manipulation

**What:** Use relative paths in marketplace.json to share resources across plugins
**When to use:** Workaround for lack of dependencies (mentioned in issue comments)
**Limitations:**
- Must use `strict: false` in marketplace entry
- Cannot use `@agent-name` references (only "use skill X" text references)
- Requires raising source path to access shared resources
- Fragile and not officially documented

**Example (from issue comment):**

```json
{
  "plugins": [
    {
      "name": "plugin-with-shared",
      "source": "./plugins/plugin-with-shared",
      "strict": false,
      "commands": ["./commands/"],
      "skills": ["../shared-skills/skill.md"]  // References parent directory
    }
  ]
}
```

### Anti-Patterns to Avoid

- **Colon-separated plugin naming:** `taches:plugin-name` is NOT the install syntax (must test to confirm)
- **Assuming dependency resolution:** Dependencies are not currently supported
- **Path traversal in sources:** Using `..` in plugin source paths not allowed
- **Duplicate plugin names:** Each plugin in marketplace must have unique name

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Plugin dependency management | Custom install scripts or meta-plugins | Wait for official support (issue #9444) | Feature actively being discussed, unofficial workarounds fragile |
| Marketplace validation | Manual JSON checking | `claude plugin validate` | Built-in validation catches schema errors |
| Plugin discovery | Custom catalog system | Official marketplace.json | Integrated with Claude CLI, auto-updates |

**Key insight:** The plugin system is actively evolving. Don't build workarounds for missing features - test what exists, document gaps, and track official feature development.

## Common Pitfalls

### Pitfall 1: Assuming Dependency Support Exists

**What goes wrong:** Design multi-plugin architecture assuming meta-plugin can install dependencies
**Why it happens:** Natural assumption based on npm/pip patterns, mentioned in roadmap documents
**How to avoid:** Verify current Claude Code version capabilities before designing
**Warning signs:** Finding feature discussions in issues but not in official docs
**Validation test:** Attempt to create plugin.json with `dependencies` field and install

### Pitfall 2: Wrong Install Syntax for Individual Plugins

**What goes wrong:** Using `taches:plugin-name` when actual syntax is `plugin-name@marketplace-name`
**Why it happens:** Colon convention used in other contexts (npm scopes, docker images)
**How to avoid:** Test actual install command syntax early in phase
**Warning signs:** Command fails with "plugin not found" or similar error
**Validation test:**
```bash
# Test both syntaxes and capture output
claude plugin install taches:plugin-a     # Expected to fail
claude plugin install plugin-a@taches     # Expected to work
```

### Pitfall 3: Relative Path Resolution Misunderstanding

**What goes wrong:** Assuming relative plugin sources work with URL-based marketplace distribution
**Why it happens:** Docs explain Git-based marketplaces clone full repo, URL-based only fetch marketplace.json
**How to avoid:** For this phase, use local or Git-based marketplace testing (not URL-based)
**Warning signs:** "Path not found" errors when installing from URL marketplace
**Validation test:** Add marketplace locally first: `claude plugin marketplace add ./test-marketplace`

### Pitfall 4: Plugin Caching and File Resolution

**What goes wrong:** Plugins copied to cache directory, references to files outside plugin directory fail
**Why it happens:** Claude Code copies plugin directory, not entire repository
**How to avoid:** Keep each test plugin completely self-contained within its directory
**Warning signs:** Commands work in development but fail after installation
**Validation test:** Verify plugin directory contains all referenced files before testing install

### Pitfall 5: Reserved Marketplace Names

**What goes wrong:** Marketplace validation fails due to reserved name
**Why it happens:** Names like `claude-code-marketplace`, `anthropic-plugins`, `official-claude-plugins` are reserved
**How to avoid:** Use clearly test-prefixed names like `test-marketplace` or `taches-validation`
**Warning signs:** Validation error: "marketplace name reserved for official use"
**Validation test:** `claude plugin validate .` before attempting to add marketplace

## Code Examples

Verified patterns from official sources:

### Minimal Plugin Manifest

```json
// .claude-plugin/plugin.json
{
  "name": "test-plugin",
  "description": "Minimal test plugin",
  "version": "1.0.0"
}
```

### Minimal Command

```markdown
<!-- commands/test-command.md -->
---
description: Test command that outputs plugin name
---

Echo "Hello from test-plugin"
```

### Complete Marketplace Definition

```json
// .claude-plugin/marketplace.json
{
  "name": "validation-marketplace",
  "owner": {
    "name": "Validation Test",
    "email": "test@example.com"
  },
  "metadata": {
    "description": "Test marketplace for multi-plugin validation",
    "version": "1.0.0"
  },
  "plugins": [
    {
      "name": "dummy-a",
      "source": "./plugins/dummy-a",
      "description": "First test plugin",
      "version": "1.0.0"
    },
    {
      "name": "dummy-b",
      "source": "./plugins/dummy-b",
      "description": "Second test plugin",
      "version": "1.0.0"
    }
  ]
}
```

### Validation and Installation Commands

```bash
# Validate marketplace structure
claude plugin validate /path/to/test-marketplace

# Add marketplace from local path
claude plugin marketplace add /path/to/test-marketplace

# List available marketplaces
claude plugin marketplace list

# Install individual plugin
claude plugin install dummy-a@validation-marketplace

# List installed plugins (capture this output)
claude plugin list

# Test command from installed plugin
# (Within Claude Code session)
/test-command
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Single plugin per repository | Multiple plugins per marketplace | Official from launch | Enables multi-plugin repositories |
| Manual plugin installation | Marketplace-based distribution | Official from launch | Centralized discovery and updates |
| N/A | Plugin dependencies | NOT YET IMPLEMENTED | Feature request open since Oct 2025 |
| Strict plugin isolation | `strict: false` workarounds | Emerged in community (2025) | Fragile workarounds for lack of dependencies |

**Current state (Claude Code v2.1.37, Feb 2026):**
- Multi-plugin marketplaces: **SUPPORTED** (official, documented, stable)
- Individual plugin installation: **SUPPORTED** (syntax: `plugin-name@marketplace-name`)
- Plugin dependencies: **NOT SUPPORTED** (open feature request #9444)
- Meta-plugins that install groups: **NOT POSSIBLE** without dependencies

**Deprecated/outdated:**
- Colon-separated naming (`taches:plugin-name`) - appears NOT to be valid syntax (needs testing to confirm)
- Assuming dependency support exists - does not exist in current version

## Open Questions

1. **What is the exact error when using colon syntax?**
   - What we know: Docs show `plugin@marketplace` syntax, not colon
   - What's unclear: What happens if colon syntax is attempted
   - Recommendation: Test `claude plugin install taches:dummy-a` and capture error message

2. **What does `claude plugin list` output after multi-plugin install?**
   - What we know: Command exists, shows installed plugins
   - What's unclear: Format of output, how multiple plugins from same marketplace are displayed
   - Recommendation: Install 2 plugins from test marketplace and capture `list` output

3. **Does marketplace name have character restrictions beyond reserved names?**
   - What we know: Reserved names documented, kebab-case recommended
   - What's unclear: Whether spaces, underscores, or special characters cause issues
   - Recommendation: Use safe kebab-case name for test, note any validation messages

4. **What happens when plugin.json includes unsupported fields like `dependencies`?**
   - What we know: Field not in schema documentation
   - What's unclear: Is it silently ignored, or does validation fail?
   - Recommendation: Test plugin with `dependencies` field and capture validation/install output

5. **Can plugins be uninstalled individually when from same marketplace?**
   - What we know: `claude plugin uninstall` command exists
   - What's unclear: Behavior with multiple plugins from same source
   - Recommendation: Test install → uninstall → re-install workflow

## Sources

### Primary (HIGH confidence)

- [Claude Code Plugin Marketplaces Documentation](https://code.claude.com/docs/en/plugin-marketplaces) - Complete marketplace.json specification, multi-plugin examples, installation syntax
- [Claude Code Plugins Documentation](https://github.com/anthropics/claude-code/blob/main/plugins/README.md) - Plugin structure, multi-plugin repository architecture
- Claude Code CLI v2.1.37 - `claude plugin --help` commands (validated locally)
- [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) - 28 production plugins in single repository (living example)

### Secondary (MEDIUM confidence)

- [GitHub Issue #9444: Plugin Dependencies Feature Request](https://github.com/anthropics/claude-code/issues/9444) - Confirms dependencies NOT supported, community discussion of workarounds, opened Oct 2025, still open Feb 2026
- WebSearch results (Jan 2026) - Confirm marketplace.json format, multi-plugin support, lack of dependency resolution

### Tertiary (LOW confidence - needs validation)

- Colon-based naming syntax (`taches:plugin-name`) - mentioned in phase context but NOT found in official documentation
- `strict: false` workarounds for shared resources - mentioned in issue comments but not officially documented
- GitHub Actions token authentication for auto-updates - documented but NOT tested in this research

## Research Gaps and Validation Needs

**CRITICAL for Phase 1:**

1. **Test colon syntax:** Phase assumes `taches:plugin-name` works - must test to confirm or deny
2. **Test dependency field:** Confirm that `dependencies` in plugin.json is ignored or causes error
3. **Capture actual CLI output:** Need real terminal output for each test case in validation evidence
4. **Verify uninstall behavior:** Ensure individual plugins can be removed without affecting others

**Lower priority (document if discovered):**

1. Behavior with symlinks in plugin directories
2. Performance with 10+ plugins in single marketplace
3. Marketplace update mechanism when plugins are modified

## Metadata

**Confidence breakdown:**
- Multi-plugin marketplace.json support: **HIGH** - Officially documented, working example repositories, verified in current CLI version
- Installation syntax: **MEDIUM** - Docs show `plugin@marketplace`, but colon syntax mentioned in phase context needs testing
- Plugin dependencies: **HIGH** - Confirmed NOT supported via official issue tracker, active community discussion
- Meta-plugin capability: **HIGH** - Cannot work without dependencies, which don't exist

**Research limitations:**
- Did not test actual plugin installation (research phase, not implementation)
- GitHub API rate limits prevented fetching some example files directly
- Some community workarounds mentioned but not fully documented or tested

**Research date:** 2026-02-09
**Valid until:** 60 days (plugin system relatively stable, but dependency feature in active discussion)
**Claude Code version researched:** 2.1.37
**Re-research triggers:** New Claude Code release, dependency support announcement, marketplace schema changes
