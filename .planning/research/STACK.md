# Stack Research: Claude Code Multi-Plugin Architecture

**Research Date:** 2026-02-09
**Claude Code Version:** 2.1.37
**Researcher:** Sonnet 4.5

---

## Executive Summary

Claude Code's plugin system (as of v2.1.37) supports multi-plugin repositories through `marketplace.json` manifests that define multiple plugin entries with distinct `source` paths. Each plugin is independently installable, but the ecosystem lacks documented conventions for namespaced installs (e.g., `claude plugin install taches:plugin-name`). The architecture supports the brownfield restructuring goal, but implementation details require empirical validation.

**Key Finding:** The current taches-cc-resources marketplace.json validates successfully with a single plugin entry. Multi-plugin configurations are structurally supported but undocumented in official sources.

---

## Plugin System Mechanics

### Directory Structure (Standard Pattern)

Claude Code expects this canonical structure per plugin:

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json          # Required: Plugin metadata
├── commands/                # Optional: Slash commands (*.md files)
├── agents/                  # Optional: Subagent definitions (*.md files)
├── skills/                  # Optional: Autonomous skills (*/SKILL.md)
├── hooks/                   # Optional: Event handlers (*.json or config)
├── .mcp.json                # Optional: MCP server configs
└── README.md                # Optional: Documentation
```

**Source:** Context7 `/anthropics/claude-code` documentation, verified against taches-cc-resources structure.

**Rationale:**
- `.claude-plugin/` directory isolates metadata from content
- Flat directory names (`commands/`, `skills/`, etc.) are discovery conventions
- Subdirectories within `commands/` create namespaces (e.g., `commands/review/security.md` → `/security (plugin:plugin-name:review)`)

**Confidence:** HIGH (documented pattern, empirically validated)

---

## Configuration Files

### plugin.json (Required)

**Location:** `.claude-plugin/plugin.json` at plugin root

**Minimal Schema:**
```json
{
  "name": "plugin-name"  // Required: kebab-case, no spaces/special chars
}
```

**Recommended Schema:**
```json
{
  "name": "plugin-name",
  "version": "1.0.0",              // Semantic versioning
  "description": "Brief purpose",
  "author": {
    "name": "Author Name",
    "email": "author@example.com",
    "url": "https://example.com"
  },
  "homepage": "https://docs.example.com",
  "repository": "https://github.com/user/plugin-name",
  "license": "MIT",
  "keywords": ["tag1", "tag2"]
}
```

**Custom Component Paths (Optional):**
```json
{
  "name": "plugin-name",
  "commands": "./custom-commands",              // Single path
  "agents": ["./agents", "./specialized-agents"], // Multiple paths (array)
  "hooks": "./config/hooks.json",
  "mcpServers": "./.mcp.json"
}
```

**Path Rules:**
- Must be relative (start with `./`)
- Forward slashes only
- Cannot use `../` (no parent navigation)
- Custom paths **supplement** defaults (do not replace)

**Rationale:** Custom paths allow plugins to integrate with non-standard directory layouts while maintaining backward compatibility with default discovery locations.

**Confidence:** HIGH (validated with `claude plugin validate`)

---

### marketplace.json (For Publishers)

**Location:** `.claude-plugin/marketplace.json` at repository root

**Current taches-cc-resources Format:**
```json
{
  "name": "taches-cc-resources",
  "owner": {
    "name": "Lex Christopherson",
    "email": "lex@glittercowboy.com"
  },
  "metadata": {
    "description": "Curated Claude Code skills and commands",
    "version": "1.0.0"
  },
  "plugins": [
    {
      "name": "taches-cc-resources",
      "source": "./",
      "description": "Skills and commands for prompt engineering",
      "version": "1.0.0",
      "strict": true
    }
  ]
}
```

**Validated:** ✅ `claude plugin validate` passed on 2026-02-09

**Multi-Plugin Hypothesis (Untested):**
```json
{
  "name": "taches",
  "owner": { ... },
  "metadata": {
    "description": "Modular Claude Code plugin collection",
    "version": "1.0.0"
  },
  "plugins": [
    {
      "name": "taches-thinking-models",
      "source": "./plugins/thinking-models",
      "description": "Mental frameworks for decision-making",
      "version": "1.0.0",
      "strict": true
    },
    {
      "name": "taches-research",
      "source": "./plugins/research",
      "description": "Research and analysis commands",
      "version": "1.0.0",
      "strict": true
    },
    {
      "name": "taches-cc-resources",
      "source": "./",
      "description": "Meta-plugin: installs all taches plugins",
      "version": "1.0.0",
      "strict": true
    }
  ]
}
```

**Key Fields:**
- `name`: Marketplace name (used in `claude plugin marketplace add user/repo`)
- `plugins[]`: Array of installable plugins
- `plugins[].name`: Plugin identifier (used in `claude plugin install <name>`)
- `plugins[].source`: Relative path to plugin root (where `.claude-plugin/plugin.json` lives)
- `strict`: Unknown purpose (present in validated config, likely error handling mode)

**Rationale:** The `plugins` array structure suggests multi-plugin support, but official docs don't demonstrate this pattern. The `source` field enables pointing to subdirectories.

**Confidence:** MEDIUM (structure validates, behavior untested)

---

## Plugin Installation Flow

### Current Behavior

```bash
# Add marketplace (once per repo)
claude plugin marketplace add glittercowboy/taches-cc-resources

# Install plugin by name (from marketplace.json plugins[].name)
claude plugin install taches-cc-resources
```

**What Happens:**
1. CLI resolves `taches-cc-resources` against added marketplaces
2. Finds matching `plugins[]` entry in marketplace.json
3. Clones/downloads repo to local cache
4. Reads `plugin.json` from `source` path
5. Symlinks/copies components to `~/.config/claude/` (inferred, no plugins dir found)
6. Makes commands/skills/agents available in new sessions

**Installation Location:** Unknown (no `~/.claude/plugins/` directory found on test system). Components may be merged into `~/.config/claude/{commands,skills,agents}/` or cached elsewhere.

**Confidence:** MEDIUM (documented commands, internal mechanics inferred)

---

### Hypothesized Namespaced Install (Untested)

**Goal:** `claude plugin install taches:thinking-models`

**Expected Behavior:**
1. CLI parses `taches` as marketplace name
2. Resolves `:thinking-models` as plugin name within that marketplace
3. Looks up `plugins[]` entry with `name: "taches-thinking-models"`
4. Installs from `source: "./plugins/thinking-models"`

**Alternative Syntax (More Likely):**
```bash
claude plugin install taches-thinking-models
```

**Rationale:** CLI help shows `plugin@marketplace` syntax for marketplace disambiguation, not `marketplace:plugin`. Colon syntax may not be supported.

**Critical Unknown:** How does CLI handle multiple plugins from same marketplace? Sequential installs or batch syntax?

**Confidence:** LOW (pure hypothesis, no documentation/examples found)

---

## Tooling & Build Requirements

### No Build Step Required

Claude Code plugins are **convention-based**, not compiled:
- Commands: Markdown files with YAML frontmatter
- Skills: Markdown files (SKILL.md) in subdirectories
- Agents: Markdown files with system prompts
- No transpilation, bundling, or packaging

**Implication:** Directory restructuring is the only technical work. No build tooling needed.

**Confidence:** HIGH (observed in taches-cc-resources, confirmed via Context7)

---

### Validation Tooling

```bash
# Validate marketplace manifest
claude plugin validate /path/to/marketplace.json

# Validate plugin manifest
claude plugin validate /path/to/plugin-dir
```

**Use Case:** Pre-commit hooks or CI checks to catch schema errors.

**Confidence:** HIGH (tested successfully)

---

### Development Workflow

```bash
# Install from local directory (dev mode)
cc --plugin-dir /path/to/plugin-dev
```

**Use Case:** Test plugin changes without publishing. Each modular plugin can be tested independently.

**Confidence:** HIGH (documented in Context7)

---

## Multi-Plugin Repository Patterns

### Pattern 1: Flat Multi-Plugin (Hypothesized)

```
taches-cc-resources/
├── .claude-plugin/
│   ├── marketplace.json       # Lists all plugins
│   └── plugin.json            # Meta-plugin (installs all)
├── plugins/
│   ├── thinking-models/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── commands/
│   ├── research/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── commands/
│   └── ...
├── commands/                  # Meta-plugin components
├── skills/
└── README.md
```

**Pros:**
- Clear separation between individual plugins and meta-plugin
- Each plugin is self-contained with own plugin.json

**Cons:**
- Adds nesting depth (requires `source: "./plugins/thinking-models"`)

**Confidence:** MEDIUM (logical structure, untested)

---

### Pattern 2: Root-Level Multi-Plugin (Alternative)

```
taches-cc-resources/
├── .claude-plugin/
│   └── marketplace.json       # Lists all plugins
├── thinking-models/
│   ├── .claude-plugin/
│   │   └── plugin.json
│   └── commands/
├── research/
│   ├── .claude-plugin/
│   │   └── plugin.json
│   └── commands/
├── meta-plugin/
│   ├── .claude-plugin/
│   │   └── plugin.json
│   └── commands/              # Empty (depends on others)
└── README.md
```

**Pros:**
- Flatter structure, shorter source paths
- All plugins at same hierarchy level

**Cons:**
- No clear "root" plugin location
- Meta-plugin looks like peer, not parent

**Confidence:** LOW (less intuitive)

---

### Recommended Approach: Pattern 1 (Flat Multi-Plugin)

**Decision Factors:**
1. **Backwards compatibility:** Root `.claude-plugin/plugin.json` maintains existing install path
2. **Discoverability:** `plugins/` directory signals modularity
3. **Future-proofing:** Aligns with common monorepo patterns (Nx, Turborepo)

**Migration Path:**
```
taches-cc-resources/
├── .claude-plugin/
│   ├── marketplace.json       # NEW: Multi-plugin manifest
│   └── plugin.json            # KEPT: Meta-plugin (all-in-one)
├── plugins/                   # NEW: Modular plugins
│   ├── thinking-models/
│   ├── research/
│   ├── extension-builder/
│   ├── planning/
│   ├── productivity/
│   ├── debugging/
│   ├── ralph/
│   ├── expertise-macos/
│   └── expertise-ios/
├── commands/                  # SYMLINK: -> plugins/*/commands
├── skills/                    # SYMLINK: -> plugins/*/skills
├── agents/                    # SYMLINK: -> plugins/*/agents
└── README.md                  # UPDATED: Document modular installs
```

**Symlink Rationale:** Maintains root-level component directories for meta-plugin without duplicating content. Users installing `taches-cc-resources` get everything via symlinks pointing to `plugins/*/`.

**Alternative (No Symlinks):** Use custom paths in root plugin.json:
```json
{
  "name": "taches-cc-resources",
  "commands": [
    "./plugins/thinking-models/commands",
    "./plugins/research/commands",
    ...
  ],
  "skills": [ "./plugins/*/skills" ],
  ...
}
```

**Caveat:** Wildcards may not be supported (undocumented). Safer to list paths explicitly.

**Confidence:** MEDIUM (logical approach, requires validation)

---

## Cross-Plugin Dependencies

### Graceful Degradation Pattern

**Use Case:** `create-plans` and `debug-like-expert` optionally load domain expertise from `~/.config/claude/skills/expertise/`.

**Implementation:** Skills check for expertise files, skip if missing:
```markdown
<load_expertise>
Check if expertise packs exist:
- Glob: ~/.config/claude/skills/expertise/macos-apps/SKILL.md
- If found: Read and incorporate into planning
- If not found: Skip (no error, no warning)
</load_expertise>
```

**No Dependency Declaration:** Plugin system lacks formal dependency management. Plugins assume components may or may not exist.

**Rationale:** Over-engineering dependency graphs for optional features adds complexity. "Works better with X, works fine without" is sufficient.

**Confidence:** HIGH (observed in taches-cc-resources logic)

---

## Validation Checklist

### Pre-Commit Requirements

- [ ] All `plugin.json` files use kebab-case names
- [ ] All paths in `plugin.json` are relative (`./`)
- [ ] `marketplace.json` validates: `claude plugin validate .claude-plugin/marketplace.json`
- [ ] Each plugin validates: `claude plugin validate plugins/plugin-name`
- [ ] No duplicate command names across plugins
- [ ] No duplicate skill names across plugins

### Post-Install Testing

- [ ] `claude plugin list` shows installed plugins
- [ ] Commands appear in `/help` output
- [ ] Skills appear in skill registry
- [ ] MCP servers connect (if applicable)
- [ ] Hooks trigger correctly (if applicable)

---

## Open Questions & Risks

### High Priority (Must Answer Before Implementation)

1. **Namespaced Install Syntax:** Does `claude plugin install taches:thinking-models` work, or must it be `claude plugin install taches-thinking-models`?
   - **Test:** Create multi-plugin marketplace.json, add marketplace, attempt both syntaxes
   - **Fallback:** Document install as `claude plugin install taches-thinking-models`

2. **Plugin Name Collision:** If two plugins define `/create-plan` command, which wins?
   - **Hypothesis:** Last installed wins (clobbers previous)
   - **Mitigation:** Namespace commands (`/plan:create` vs `/plan:run`) or use subfolders (`commands/plan/create.md`)

3. **Meta-Plugin Implementation:** How do you make a plugin depend on others?
   - **Hypothesis:** Meta-plugin's `plugin.json` uses custom paths pointing to sibling plugins
   - **Alternative:** Meta-plugin is just a marketplace entry with no actual content, installs siblings via install script

### Medium Priority (Can Discover During Implementation)

4. **Symlink Support:** Do Claude Code's plugin loaders follow symlinks?
   - **Test:** Create symlink from `commands/` → `plugins/thinking-models/commands/`, install, check `/help`

5. **Wildcard Paths:** Does `"commands": ["./plugins/*/commands"]` expand correctly?
   - **Hypothesis:** No (undocumented feature)
   - **Fallback:** List paths explicitly

6. **Plugin Update Semantics:** If user installs `taches-thinking-models`, then installs `taches-cc-resources` (meta), does the former get orphaned/duplicated?
   - **Risk:** Component conflicts or duplication
   - **Mitigation:** Documentation warns to uninstall individual plugins before installing meta

### Low Priority (Nice to Know)

7. **Installation Cache Location:** Where do plugins actually get stored?
   - **Finding:** No `~/.claude/plugins/` directory exists
   - **Hypothesis:** Merged into `~/.config/claude/{commands,skills,agents}/` or stored in `~/.claude/cache/`

8. **Marketplace Priority:** If multiple marketplaces provide same plugin name, which wins?
   - **Current Behavior:** Likely first-match or explicit `plugin@marketplace` syntax

---

## Recommendations for Roadmap

### Phase 1: Validate Multi-Plugin Support (Critical)

**Actions:**
1. Create test `marketplace.json` with 2 dummy plugins
2. Add marketplace locally: `claude plugin marketplace add /path/to/test-repo`
3. Attempt install: `claude plugin install test-plugin-1`
4. Verify install: `claude plugin list`, `/help`
5. Attempt second install: `claude plugin install test-plugin-2`
6. Check for conflicts/clobbers

**Success Criteria:**
- Both plugins install independently
- Commands from both appear in `/help`
- No file conflicts reported

**Failure Modes:**
- CLI doesn't recognize plugin names → investigate syntax
- Second install clobbers first → namespace commands
- Validation fails → adjust schema

---

### Phase 2: Implement Directory Restructure (Low Risk)

**Constraints:**
- No content changes to commands/skills/agents
- All internal file references updated (absolute → relative paths)
- README updated with new install options

**Structure Decision:** Use Pattern 1 (Flat Multi-Plugin with `plugins/` subdirectory)

**Testing:**
- Validate each plugin: `claude plugin validate plugins/thinking-models`
- Validate marketplace: `claude plugin validate .claude-plugin/marketplace.json`
- Install locally: `cc --plugin-dir plugins/thinking-models`

---

### Phase 3: Meta-Plugin Strategy (Design Decision Required)

**Option A: Symlink Aggregation**
- Root `commands/` → symlinks to `plugins/*/commands/`
- Meta-plugin `plugin.json` uses default paths
- Simple, no custom path config

**Option B: Custom Paths**
- Meta-plugin `plugin.json` lists all plugin subdirectories
- No symlinks, explicit aggregation
- More verbose, but avoids symlink compatibility risks

**Option C: Empty Meta-Plugin**
- Meta-plugin is just a marketplace entry
- Post-install script runs `claude plugin install` for each submodule
- Complex, requires install hooks (may not exist)

**Recommendation:** Start with Option A, fall back to Option B if symlinks fail.

---

### Phase 4: Upstream Proposal (Post-Validation)

**Deliverables:**
- PR to glittercowboy/taches-cc-resources
- MIGRATION.md explaining changes
- Updated README with modular install examples
- Validation evidence (screenshots of installs working)

**Acceptance Criteria:**
- Backwards compatible: `claude plugin install taches-cc-resources` still works
- Modular installs: `claude plugin install taches-thinking-models` works
- No breaking changes to existing users

---

## Confidence Levels Summary

| Aspect | Confidence | Evidence |
|--------|-----------|----------|
| Plugin directory structure | HIGH | Documented, empirically validated |
| plugin.json schema | HIGH | Validated with CLI tool |
| marketplace.json structure | MEDIUM | Validates, but multi-plugin untested |
| Multi-plugin install flow | LOW | Hypothesized, no examples found |
| Namespaced install syntax | LOW | No documentation or examples |
| Meta-plugin implementation | MEDIUM | Logical approach, needs testing |
| Component path wildcards | LOW | Not documented, likely unsupported |
| Cross-plugin dependencies | HIGH | Observed graceful skip pattern |

---

## References

### Official Sources
- Context7 `/anthropics/claude-code` documentation (accessed 2026-02-09)
- Claude Code v2.1.37 CLI help output
- Validated `marketplace.json` from taches-cc-resources

### Empirical Findings
- `claude plugin validate` passes on current taches-cc-resources manifest
- No `~/.claude/plugins/` directory found on test system
- Commands in taches-cc-resources follow documented structure

### Gaps in Documentation
- Multi-plugin marketplace.json examples (not found)
- Namespaced install syntax (not documented)
- Plugin installation internals (cache location, merge strategy)
- Meta-plugin patterns (no official examples)

---

## Next Steps

1. **Immediate:** Run Phase 1 validation tests with dummy plugins
2. **After validation:** Document actual multi-plugin behavior in STACK.md addendum
3. **Before restructure:** Decide on symlink vs custom-path approach for meta-plugin
4. **Post-restructure:** Test all 9 plugins + meta-plugin locally before proposing upstream

---

**Document Status:** Draft pending empirical validation
**Last Updated:** 2026-02-09
**Next Review:** After Phase 1 validation completes
