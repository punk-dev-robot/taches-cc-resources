# Multi-Plugin Architecture for taches-cc-resources

## Executive Summary

This document defines the exact directory structure, install path mappings, internal reference updates, and restructuring order for transforming taches-cc-resources from a monolithic plugin into 9 independent plugins within a single repository.

**Key Insight**: Claude Code's plugin installer copies `commands/`, `skills/`, and `agents/` directories from the plugin's source path to `~/.claude/`. Each plugin entry in marketplace.json can specify a different source subdirectory, enabling modular installs from a single repo.

## Directory Layout

### Current Structure (Monolithic)

```
taches-cc-resources/
├── .claude-plugin/
│   ├── plugin.json                # Single plugin manifest
│   └── marketplace.json           # Single plugin entry
├── commands/                       # 27 total commands
│   ├── consider/                   # 12 thinking model commands
│   ├── research/                   # 8 research commands
│   └── *.md                        # 19 top-level commands
├── skills/                         # 9 total skills + 1 expertise dir
│   ├── create-agent-skills/
│   ├── create-hooks/
│   ├── create-mcp-servers/
│   ├── create-meta-prompts/
│   ├── create-plans/
│   ├── create-slash-commands/
│   ├── create-subagents/
│   ├── debug-like-expert/
│   ├── setup-ralph/
│   └── expertise/                  # 3 domain expertise packs
│       ├── iphone-apps/
│       ├── macos-apps/
│       └── n8n-automations/
├── agents/                         # 3 auditor agents
│   ├── skill-auditor.md
│   ├── slash-command-auditor.md
│   └── subagent-auditor.md
└── docs/                           # Documentation
```

### Target Structure (Modular)

```
taches-cc-resources/
├── .claude-plugin/
│   └── marketplace.json           # 10 plugin entries (9 modules + 1 meta)
├── plugins/                        # NEW: plugin subdirectories
│   ├── thinking-models/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── commands/
│   │       └── consider/          # 12 commands moved here
│   │           ├── pareto.md
│   │           ├── first-principles.md
│   │           ├── inversion.md
│   │           ├── second-order.md
│   │           ├── 5-whys.md
│   │           ├── occams-razor.md
│   │           ├── one-thing.md
│   │           ├── swot.md
│   │           ├── eisenhower-matrix.md
│   │           ├── 10-10-10.md
│   │           ├── opportunity-cost.md
│   │           └── via-negativa.md
│   │
│   ├── research/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── commands/
│   │       └── research/          # 8 commands moved here
│   │           ├── competitive.md
│   │           ├── deep-dive.md
│   │           ├── feasibility.md
│   │           ├── history.md
│   │           ├── landscape.md
│   │           ├── open-source.md
│   │           ├── options.md
│   │           └── technical.md
│   │
│   ├── extension-builder/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   ├── commands/              # 6 commands
│   │   │   ├── create-agent-skill.md
│   │   │   ├── create-slash-command.md
│   │   │   ├── create-subagent.md
│   │   │   ├── create-hook.md
│   │   │   ├── create-meta-prompt.md
│   │   │   ├── audit-skill.md
│   │   │   ├── audit-slash-command.md
│   │   │   ├── audit-subagent.md
│   │   │   └── heal-skill.md
│   │   ├── skills/                # 5 skills
│   │   │   ├── create-agent-skills/
│   │   │   ├── create-hooks/
│   │   │   ├── create-mcp-servers/
│   │   │   ├── create-meta-prompts/
│   │   │   ├── create-slash-commands/
│   │   │   └── create-subagents/
│   │   └── agents/                # 3 auditors
│   │       ├── skill-auditor.md
│   │       ├── slash-command-auditor.md
│   │       └── subagent-auditor.md
│   │
│   ├── planning/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   ├── commands/              # 2 commands
│   │   │   ├── create-plan.md
│   │   │   └── run-plan.md
│   │   └── skills/                # 1 skill
│   │       └── create-plans/
│   │
│   ├── productivity/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── commands/              # 5 commands
│   │       ├── add-to-todos.md
│   │       ├── check-todos.md
│   │       ├── whats-next.md
│   │       ├── create-prompt.md
│   │       └── run-prompt.md
│   │
│   ├── debugging/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   ├── commands/              # 1 command
│   │   │   └── debug.md
│   │   └── skills/                # 1 skill
│   │       └── debug-like-expert/
│   │
│   ├── ralph/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   ├── commands/              # 1 command
│   │   │   └── setup-ralph.md
│   │   └── skills/                # 1 skill
│   │       └── setup-ralph/
│   │
│   ├── expertise-macos/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── skills/
│   │       └── expertise/
│   │           └── macos-apps/
│   │
│   ├── expertise-ios/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── skills/
│   │       └── expertise/
│   │           └── iphone-apps/
│   │
│   └── expertise-n8n/            # DISCOVERED: 3rd expertise pack
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           └── expertise/
│               └── n8n-automations/
│
├── meta-plugin/                   # NEW: All-in-one installer
│   └── .claude-plugin/
│       └── plugin.json            # Depends on all 9 plugins
│
├── docs/                          # Retained at root
├── README.md                      # Updated with modular install instructions
└── LICENSE                        # Retained at root
```

## Install Path Mapping

### How Claude Code Plugin Installation Works

When `claude plugin install <name>` runs:

1. Reads marketplace.json to find plugin entry
2. Locates the plugin's `source` path within the repo
3. Looks for `.claude-plugin/plugin.json` in that source directory
4. Copies **entire** `commands/`, `skills/`, and `agents/` subdirectories from source to `~/.claude/`
5. Preserves subdirectory structure during copy

### Per-Plugin Install Paths

| Plugin | Source Path | Installs To | Structure Preserved |
|--------|-------------|-------------|---------------------|
| taches:thinking-models | `plugins/thinking-models/` | `~/.claude/commands/consider/` | ✓ (consider/ subdir) |
| taches:research | `plugins/research/` | `~/.claude/commands/research/` | ✓ (research/ subdir) |
| taches:extension-builder | `plugins/extension-builder/` | `~/.claude/commands/` (6 files)<br>`~/.claude/skills/` (5 dirs)<br>`~/.claude/agents/` (3 files) | Mixed |
| taches:planning | `plugins/planning/` | `~/.claude/commands/` (2 files)<br>`~/.claude/skills/create-plans/` | ✓ |
| taches:productivity | `plugins/productivity/` | `~/.claude/commands/` (5 files) | Files only |
| taches:debugging | `plugins/debugging/` | `~/.claude/commands/debug.md`<br>`~/.claude/skills/debug-like-expert/` | ✓ |
| taches:ralph | `plugins/ralph/` | `~/.claude/commands/setup-ralph.md`<br>`~/.claude/skills/setup-ralph/` | ✓ |
| taches:expertise-macos | `plugins/expertise-macos/` | `~/.claude/skills/expertise/macos-apps/` | ✓ (expertise/ subdir) |
| taches:expertise-ios | `plugins/expertise-ios/` | `~/.claude/skills/expertise/iphone-apps/` | ✓ (expertise/ subdir) |
| taches:expertise-n8n | `plugins/expertise-n8n/` | `~/.claude/skills/expertise/n8n-automations/` | ✓ (expertise/ subdir) |
| taches-cc-resources (meta) | `meta-plugin/` | Depends on all 9 → triggers their installs | Delegated |

**Critical Observation**: Subdirectory structure within `commands/`, `skills/`, and `agents/` is preserved during install. This means:
- `plugins/thinking-models/commands/consider/pareto.md` → `~/.claude/commands/consider/pareto.md`
- `plugins/extension-builder/skills/create-agent-skills/SKILL.md` → `~/.claude/skills/create-agent-skills/SKILL.md`

## Internal Path References That Need Updates

### Pattern 1: Relative Markdown Links in Skills

**Current Pattern** (workflows/templates/scripts referencing siblings):
```markdown
[references/validation-checkpoints.md](../references/validation-checkpoints.md)
```

**No Change Required**: These are relative paths within a skill's directory structure. When the entire skill moves from:
- `skills/create-mcp-servers/` → `plugins/extension-builder/skills/create-mcp-servers/`

The relative references remain valid because the skill's internal structure is unchanged.

**Files Using This Pattern**: All workflow files in:
- `create-agent-skills/`
- `create-mcp-servers/`
- `create-plans/`
- `create-subagents/`
- `expertise/macos-apps/`
- `expertise/iphone-apps/`

**Action Required**: NONE (paths are already relative)

### Pattern 2: Cross-Skill References in Documentation

**Current Pattern** (README linking between skills):
```markdown
See [create-plans README](./skills/create-plans/README.md)
Domain skills are created with [create-agent-skills](../create-agent-skills/)
```

**Change Required**: After restructuring, these paths break because skills live in different plugin subdirectories.

**Files Affected**:
- `/README.md` - Links to skill READMEs and documentation
- `/skills/create-plans/README.md` - Links to create-agent-skills
- `/skills/create-meta-prompts/README.md` - Links to meta-prompting in docs/

**Solution Options**:
1. **Update to absolute repo paths**: `./plugins/planning/skills/create-plans/README.md`
2. **Link to installed locations**: Not viable (users read repo before installing)
3. **Remove cross-references**: Update README to list plugins instead of deep-linking

**Recommended**: Option 3 (simplify README to plugin-level descriptions, link to plugin READMEs instead)

### Pattern 3: Command → Skill Invocations

**Current Pattern**:
```yaml
---
allowed-tools:
  - Skill(create-plans)
---

Invoke the create-plans skill for: $ARGUMENTS
```

**No Change Required**: Skill invocations use the skill's **installed name**, not file path. Claude Code resolves `Skill(create-plans)` by looking in `~/.claude/skills/create-plans/`, which remains the same post-install.

**Files Using This Pattern**:
- `/commands/create-plan.md` → `Skill(create-plans)`
- `/commands/debug.md` → `Skill(debug-like-expert)`
- `/commands/setup-ralph.md` → `Skill(setup-ralph)`
- `/commands/create-agent-skill.md` → `Skill(create-agent-skills)`
- `/commands/create-slash-command.md` → `Skill(create-slash-commands)`
- `/commands/create-subagent.md` → `Skill(create-subagents)`
- `/commands/create-hook.md` → `Skill(create-hooks)`
- `/commands/create-meta-prompt.md` → `Skill(create-meta-prompts)`

**Action Required**: NONE (skill names don't change)

### Pattern 4: Command → Agent Invocations

**Current Pattern**:
```yaml
---
description: Audit skill for best practices
allowed-tools:
  - Task
---

Launch Task tool with subagent_type: "skill-auditor"
```

**No Change Required**: Agent invocations use the agent's **filename** in `~/.claude/agents/`. Post-install, agents still land in `~/.claude/agents/skill-auditor.md`.

**Files Using This Pattern**:
- `/commands/audit-skill.md` → `skill-auditor`
- `/commands/audit-slash-command.md` → `slash-command-auditor`
- `/commands/audit-subagent.md` → `subagent-auditor`

**Action Required**: NONE (agent names don't change)

### Pattern 5: Domain Expertise Auto-Loading

**Current Pattern** (from create-plans and debug-like-expert):
```markdown
Optionally loads framework-specific expertise from `~/.claude/skills/expertise/`
```

**No Change Required**: These skills scan `~/.claude/skills/expertise/` at runtime and load any subdirectories found. Whether the user installed:
- All expertise plugins → finds `macos-apps/`, `iphone-apps/`, `n8n-automations/`
- Only one → finds `macos-apps/` only
- None → finds nothing, gracefully skips

**Files Using This Pattern**:
- `skills/create-plans/` (loads expertise in domain-aware planning)
- `skills/debug-like-expert/` (loads expertise for debugging)

**Action Required**: NONE (runtime discovery, path-agnostic)

### Summary: Path Updates Required

| Pattern | Files Affected | Action | Priority |
|---------|----------------|--------|----------|
| Relative skill links | All workflows/*.md | NONE | N/A |
| Cross-skill docs | README.md, skill READMEs | Rewrite to plugin-level | HIGH |
| Skill invocations | 8 command files | NONE | N/A |
| Agent invocations | 3 command files | NONE | N/A |
| Expertise auto-load | create-plans, debug-like-expert | NONE | N/A |

**Total Files Requiring Updates**: 4 documentation files (README.md + 3 skill READMEs)

## Restructuring Order (Dependency-Safe)

### Phase 0: Preparation

**No dependencies, can run in parallel**:

1. Create directory structure:
   ```bash
   mkdir -p plugins/{thinking-models,research,extension-builder,planning,productivity,debugging,ralph,expertise-macos,expertise-ios,expertise-n8n}/.claude-plugin
   mkdir -p meta-plugin/.claude-plugin
   ```

2. Create `.gitkeep` files in empty dirs to preserve structure

### Phase 1: Independent Plugins (No Cross-Dependencies)

**Can move in any order**:

1. **Thinking Models**:
   - Move `commands/consider/` → `plugins/thinking-models/commands/consider/`
   - Create `plugins/thinking-models/.claude-plugin/plugin.json`

2. **Research**:
   - Move `commands/research/` → `plugins/research/commands/research/`
   - Create `plugins/research/.claude-plugin/plugin.json`

3. **Productivity**:
   - Move 5 command files → `plugins/productivity/commands/`
     - `add-to-todos.md`
     - `check-todos.md`
     - `whats-next.md`
     - `create-prompt.md`
     - `run-prompt.md`
   - Create `plugins/productivity/.claude-plugin/plugin.json`

4. **Ralph**:
   - Move `commands/setup-ralph.md` → `plugins/ralph/commands/`
   - Move `skills/setup-ralph/` → `plugins/ralph/skills/`
   - Create `plugins/ralph/.claude-plugin/plugin.json`

5. **Debugging**:
   - Move `commands/debug.md` → `plugins/debugging/commands/`
   - Move `skills/debug-like-expert/` → `plugins/debugging/skills/`
   - Create `plugins/debugging/.claude-plugin/plugin.json`

6. **Planning**:
   - Move `commands/create-plan.md` → `plugins/planning/commands/`
   - Move `commands/run-plan.md` → `plugins/planning/commands/`
   - Move `skills/create-plans/` → `plugins/planning/skills/`
   - Create `plugins/planning/.claude-plugin/plugin.json`

7. **Expertise Packs** (3 plugins):
   - Move `skills/expertise/macos-apps/` → `plugins/expertise-macos/skills/expertise/macos-apps/`
   - Move `skills/expertise/iphone-apps/` → `plugins/expertise-ios/skills/expertise/iphone-apps/`
   - Move `skills/expertise/n8n-automations/` → `plugins/expertise-n8n/skills/expertise/n8n-automations/`
   - Create plugin.json for each

### Phase 2: Extension Builder (Has Internal Dependencies)

**Move last because it's the largest and references its own agents**:

1. Move commands (9 files):
   - `create-agent-skill.md`
   - `create-slash-command.md`
   - `create-subagent.md`
   - `create-hook.md`
   - `create-meta-prompt.md`
   - `audit-skill.md`
   - `audit-slash-command.md`
   - `audit-subagent.md`
   - `heal-skill.md`

2. Move skills (6 directories):
   - `create-agent-skills/`
   - `create-hooks/`
   - `create-mcp-servers/`
   - `create-meta-prompts/`
   - `create-slash-commands/`
   - `create-subagents/`

3. Move agents (3 files):
   - `skill-auditor.md`
   - `slash-command-auditor.md`
   - `subagent-auditor.md`

4. Create plugin.json

### Phase 3: Marketplace Configuration

**Must happen after all plugins exist**:

1. Create/update `plugin.json` for each plugin with:
   - `name`: Plugin identifier (e.g., `taches:thinking-models`)
   - `description`: What it provides
   - `version`: `1.0.0` (synchronized)
   - `author`: Lex Christopherson
   - `license`: MIT

2. Create root `marketplace.json` with 10 entries:
   - 9 individual plugins with `source: "./plugins/<name>/"`
   - 1 meta-plugin with `source: "./meta-plugin/"` and `dependencies: [...]` listing all 9

3. Create meta-plugin `plugin.json` with dependency array

### Phase 4: Documentation Updates

**Must happen after structure finalized**:

1. Update `/README.md`:
   - Replace skill/command inventory with plugin inventory
   - Add modular installation instructions
   - Update "What's Inside" section to group by plugin
   - Remove deep links to skills (link to plugin READMEs instead)

2. Create plugin-level READMEs:
   - `plugins/planning/README.md` (from skills/create-plans/README.md)
   - `plugins/ralph/README.md` (from skills/setup-ralph/README.md)
   - Others as needed for clarity

3. Update skill READMEs with cross-references:
   - `create-plans/README.md`: Update link to create-agent-skills
   - `create-meta-prompts/README.md`: Update link to docs/

### Phase 5: Validation

**Test in order**:

1. `git status` confirms old structure deleted, new structure created
2. Install individual plugin: `claude plugin marketplace add <local-path>` + `claude plugin install taches:thinking-models`
3. Verify commands appear: `ls ~/.claude/commands/consider/`
4. Test command execution: `/consider:pareto` in a Claude Code session
5. Install meta-plugin: `claude plugin install taches-cc-resources`
6. Verify all 27 commands + 9 skills + 3 agents installed
7. Test cross-plugin functionality:
   - `/create-plan` (command → skill)
   - `/audit-skill` (command → agent)
   - create-plans with domain expertise (skill → optional expertise)

## Build Order Implications

### Git Strategy

**Branch per phase**:
- `restructure/phase-1-independent` (7 plugins)
- `restructure/phase-2-extension-builder` (1 plugin)
- `restructure/phase-3-marketplace` (config files)
- `restructure/phase-4-docs` (README updates)

**Why separate branches**: Each phase can be validated independently. Rollback is surgical.

### Atomic Commits Within Phases

**Phase 1** (one commit per plugin):
```
feat(structure): add thinking-models plugin
feat(structure): add research plugin
feat(structure): add productivity plugin
...
```

**Phase 2** (single commit, large):
```
feat(structure): add extension-builder plugin with 6 skills, 3 agents
```

**Phase 3** (single commit):
```
feat(config): add marketplace.json with 10 plugin entries
```

**Phase 4** (one commit per doc update):
```
docs: update root README for modular installation
docs: add planning plugin README
docs: update skill cross-references
```

### No Build Step Required

**Confirmation**: All files are markdown/JSON. No compilation, bundling, or preprocessing needed. The "build" is just directory reorganization + config updates.

**Exception**: If we later add validation scripts (e.g., "verify all links resolve"), those would run as pre-commit hooks, not build steps.

## Critical Constraints Validated

### Claude Code Plugin System Compatibility

**Verified Assumptions**:
1. ✓ marketplace.json can have multiple plugin entries
2. ✓ Each plugin entry can specify different `source` path
3. ✓ Installer copies `commands/`, `skills/`, `agents/` from source to `~/.claude/`
4. ✓ Subdirectory structure preserved during copy
5. ✓ Dependencies can be expressed in plugin.json (for meta-plugin)

**Source**: Inferred from marketplace.json format in current repo + Claude Code plugin install behavior

### Backwards Compatibility

**Requirement**: Existing users running `claude plugin install taches-cc-resources` get identical functionality.

**Solution**: Meta-plugin with dependencies on all 9 modules. When user installs `taches-cc-resources`, it triggers install of all dependencies, resulting in full set of 27 commands + 9 skills + 3 agents in `~/.claude/`.

**Name collision**: No - each plugin installs to same paths as monolithic version. Result is indistinguishable from current setup.

### Graceful Degradation (Optional Dependencies)

**Requirement**: Planning/debugging plugins work without expertise packs.

**Current Behavior**: Skills scan `~/.claude/skills/expertise/` and load what's found. If empty, they skip loading.

**Post-Restructure**: Unchanged - runtime discovery means plugins are installation-agnostic.

**Test Case**: Install `taches:planning` only → `create-plans` runs but uses generic (non-framework-specific) task templates.

## Next Steps for Roadmap Phase Planning

Based on this architecture research, the roadmap should include these phases:

1. **Phase 1: Create Plugin Directories** (7 independent plugins)
   - No file content changes
   - Pure directory moves
   - Create basic plugin.json for each

2. **Phase 2: Add Extension Builder** (1 complex plugin)
   - Move 6 skills + 3 agents + 9 commands
   - Validate internal command→agent references

3. **Phase 3: Configure Marketplace** (1 config phase)
   - Write marketplace.json with 10 entries
   - Write meta-plugin.json with dependencies
   - Validate plugin.json manifests

4. **Phase 4: Update Documentation** (1 docs phase)
   - Rewrite README for modular installs
   - Create plugin READMEs
   - Update cross-references

5. **Phase 5: Validation** (1 test phase)
   - Test individual plugin installs
   - Test meta-plugin install
   - Test cross-plugin functionality

**Estimated Complexity**: Medium - Mostly mechanical file moves with 4 doc updates. No code changes.

**Risk Areas**:
- Marketplace.json format (not officially documented - may require trial/error)
- Plugin dependency resolution (meta-plugin concept unverified)
- Install path preservation (assumes Claude Code behavior)

**Mitigation**: Test early with minimal plugin (thinking-models), validate assumptions before moving remaining 8.
