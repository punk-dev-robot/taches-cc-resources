# Phase 4: Extension Builder Plugin - Research

**Researched:** 2026-02-09
**Domain:** Claude Code command→agent invocation, plugin-local resource resolution, extension tooling architecture
**Confidence:** MEDIUM-HIGH

## Summary

Phase 4 creates the extension-builder plugin containing 9 commands (3 audit + 5 create + 1 heal), 6 creation skills, and 3 auditor agents—the largest plugin with 78 files total. The technical challenge is validating that command→agent invocations work correctly when both command and agent live within the same plugin, rather than at repository root.

The core question: How does Claude Code resolve agent references when invoked from plugin-installed commands? The audit commands use implicit subagent invocation (no `allowed-tools` declaration—Claude must discover agents by name), while creation commands use explicit `allowed-tools: Skill(skill-name)` declarations.

**Primary recommendation:** Follow Phase 3 migration patterns (whole-directory git mv for skills, individual file moves for commands/agents). The critical validation point is testing command→agent invocation post-migration to confirm plugin-local agent discovery works correctly.

## Standard Stack

### Core Tools
| Tool | Version | Purpose | Why Standard |
|------|---------|---------|--------------|
| git mv | Git 2.x+ | Preserve file history across moves | Native git, only way to maintain history |
| Claude Code CLI | 2.1.37+ | Plugin validation, invocation testing | Official tooling for plugin development |

### Supporting Tools
| Tool | Version | Purpose | When to Use |
|------|---------|---------|-------------|
| git log --follow | Git 2.x+ | Verify history preservation | After each migration |
| claude plugin validate | 2.1.37+ | Validate plugin.json syntax | Before committing |

**Installation:**
All tools already available in current environment.

## Architecture Patterns

### Recommended Directory Structure

```
plugins/extension-builder/
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   ├── audit-skill.md              # Invokes skill-auditor agent
│   ├── audit-slash-command.md      # Invokes slash-command-auditor agent
│   ├── audit-subagent.md           # Invokes subagent-auditor agent
│   ├── heal-skill.md               # Standalone (allowed-tools: [Read, Edit, Bash])
│   ├── create-agent-skill.md       # Invokes Skill(create-agent-skills)
│   ├── create-hook.md              # Invokes Skill(create-hooks)
│   ├── create-meta-prompt.md       # Invokes Skill(create-meta-prompts)
│   ├── create-slash-command.md     # Invokes Skill(create-slash-commands)
│   └── create-subagent.md          # Invokes Skill(create-subagents)
├── agents/
│   ├── skill-auditor.md            # Invoked by audit-skill
│   ├── slash-command-auditor.md    # Invoked by audit-slash-command
│   └── subagent-auditor.md         # Invoked by audit-subagent
└── skills/
    ├── create-agent-skills/        # 26 files (SKILL.md + references + templates + workflows)
    ├── create-hooks/               # 7 files
    ├── create-mcp-servers/         # 18 files
    ├── create-meta-prompts/        # 10 files
    ├── create-slash-commands/      # 6 files
    └── create-subagents/           # 6 files
```

**Total:** 78 files (9 commands + 3 agents + 6 skills with 66 internal files)

### Pattern 1: Command→Agent Invocation (Implicit Discovery)

**What:** Commands that invoke agents without explicit `allowed-tools` declaration

**When used:** Audit commands (audit-skill, audit-slash-command, audit-subagent)

**How it works:**
```markdown
---
description: Audit skill for YAML compliance and best practices
argument-hint: <skill-path>
---

<objective>
Invoke the skill-auditor subagent to audit the skill at $ARGUMENTS
</objective>
```

**No `allowed-tools` field** — Claude must discover the `skill-auditor` agent by name. This relies on Claude Code's agent resolution mechanism.

**Discovery assumption:** Claude Code resolves agents from:
1. Plugin-local `agents/` directory first (if installed via plugin)
2. Global `~/.claude/agents/` directory as fallback
3. Root-level `agents/` directory (monolithic structure)

**Critical validation point:** After migration, test that `/audit-skill skills/some-skill/SKILL.md` successfully invokes `plugins/extension-builder/agents/skill-auditor.md` when extension-builder plugin is installed.

### Pattern 2: Command→Skill Invocation (Explicit Declaration)

**What:** Commands that explicitly declare skill dependency via `allowed-tools`

**When used:** Creation commands (create-agent-skill, create-hook, create-meta-prompt, create-slash-command, create-subagent)

**How it works:**
```markdown
---
description: Create a new slash command following best practices
argument-hint: [command description or requirements]
allowed-tools: Skill(create-slash-commands)
---

Invoke the create-slash-commands skill for: $ARGUMENTS
```

**Explicit declaration** via `allowed-tools: Skill(skill-name)` frontmatter field. Claude Code uses this to:
1. Restrict available tools to declared list
2. Load skill from plugin-local `skills/` directory
3. Validate skill exists before command execution

**Evidence from Phase 3:** Planning plugin successfully uses this pattern:
- `plugins/planning/commands/create-plan.md` → `allowed-tools: Skill(create-plans)`
- `plugins/planning/skills/create-plans/SKILL.md` ✓ Works after migration

**Confidence:** HIGH — Pattern proven in Phase 3 debugging and planning plugins.

### Pattern 3: Skill Directory Migration (Phase 3 Pattern Reuse)

**What:** Move entire skill directory as single unit to preserve internal structure

**When to use:** All 6 creation skills (create-agent-skills, create-hooks, create-mcp-servers, create-meta-prompts, create-slash-commands, create-subagents)

**Why:** Skills contain relative path references (references/, templates/, workflows/) that break if moved piecemeal

**Example:**
```bash
# Create target structure
mkdir -p plugins/extension-builder/skills

# Move entire skill directories
git mv skills/create-agent-skills plugins/extension-builder/skills/create-agent-skills
git mv skills/create-hooks plugins/extension-builder/skills/create-hooks
git mv skills/create-mcp-servers plugins/extension-builder/skills/create-mcp-servers
git mv skills/create-meta-prompts plugins/extension-builder/skills/create-meta-prompts
git mv skills/create-slash-commands plugins/extension-builder/skills/create-slash-commands
git mv skills/create-subagents plugins/extension-builder/skills/create-subagents

# Verify structure preserved for each skill
ls -R plugins/extension-builder/skills/create-agent-skills/
# Should show: SKILL.md, references/, templates/, workflows/ (if applicable)
```

**Evidence:** Phase 3 successfully migrated 5 skills using whole-directory moves. Pattern proven stable.

### Pattern 4: Individual File Migration (Commands and Agents)

**What:** Move individual command and agent files to plugin directories

**When to use:** All 9 command files and 3 agent files

**Why:** Single files with no internal dependencies. Individual moves preserve history while allowing flexible placement.

**Example:**
```bash
# Create target structure
mkdir -p plugins/extension-builder/commands
mkdir -p plugins/extension-builder/agents

# Move audit commands individually
git mv commands/audit-skill.md plugins/extension-builder/commands/audit-skill.md
git mv commands/audit-slash-command.md plugins/extension-builder/commands/audit-slash-command.md
git mv commands/audit-subagent.md plugins/extension-builder/commands/audit-subagent.md

# Move creation commands individually
git mv commands/create-agent-skill.md plugins/extension-builder/commands/create-agent-skill.md
git mv commands/create-hook.md plugins/extension-builder/commands/create-hook.md
git mv commands/create-meta-prompt.md plugins/extension-builder/commands/create-meta-prompt.md
git mv commands/create-slash-command.md plugins/extension-builder/commands/create-slash-command.md
git mv commands/create-subagent.md plugins/extension-builder/commands/create-subagent.md

# Move heal-skill command
git mv commands/heal-skill.md plugins/extension-builder/commands/heal-skill.md

# Move agent files individually
git mv agents/skill-auditor.md plugins/extension-builder/agents/skill-auditor.md
git mv agents/slash-command-auditor.md plugins/extension-builder/agents/slash-command-auditor.md
git mv agents/subagent-auditor.md plugins/extension-builder/agents/subagent-auditor.md
```

### Pattern 5: Plugin Manifest Creation

**What:** Create `.claude-plugin/plugin.json` after file migration

**Example:**
```json
{
  "name": "extension-builder",
  "description": "Build and audit Claude Code extensions: skills, commands, subagents, hooks, and MCP servers",
  "version": "1.0.0",
  "author": {
    "name": "Lex Christopherson",
    "email": "lex@glittercowboy.com"
  },
  "homepage": "https://github.com/glittercowboy/taches-cc-resources",
  "repository": "https://github.com/glittercowboy/taches-cc-resources",
  "license": "MIT",
  "keywords": ["extension", "builder", "skills", "commands", "subagents", "hooks", "mcp"]
}
```

**Critical fields:**
- `name`: "extension-builder" (matches inventory classification)
- `description`: Covers both creation and auditing capabilities
- `keywords`: Broad coverage for discoverability

### Anti-Patterns to Avoid

- **Moving skill SKILL.md separately from subdirectories:** Breaks relative path references. Always move entire skill directory.
- **Assuming agent discovery works without testing:** Command→agent invocation is untested in plugin context. MUST validate post-migration.
- **Forgetting cross-plugin doc link:** `skills/create-plans/README.md:155` references `../create-agent-skills/` — this breaks when create-agent-skills moves to extension-builder. Fix in Phase 3 PLAN or document in Phase 4 PLAN.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Agent discovery testing | Manual testing in live environment | Automated test command invocation | Reproducible, documentable, rollback-safe |
| Skill migration | Custom script | Phase 3 proven git mv pattern | Reduces errors, preserves history |
| Path reference validation | Manual file inspection | rg/grep for pattern matching | Comprehensive, catches edge cases |

**Key insight:** Command→agent invocation is the unknown variable. Phase 3 validated command→skill pattern. Phase 4 must validate command→agent pattern works when both live in same plugin.

## Common Pitfalls

### Pitfall 1: Agent Discovery Failure After Migration

**What goes wrong:** Commands that invoke agents work in monolithic structure but fail after plugin migration.

**Why it happens:** Assumption that agent discovery is path-independent. May depend on root-level `agents/` directory.

**How to avoid:**
1. Test invocation immediately after migration
2. Use real test case: `/audit-skill skills/some-test-skill/SKILL.md`
3. Check Claude Code logs for agent resolution errors

**Warning signs:**
- Error: "Agent 'skill-auditor' not found"
- Command executes but without agent context
- Audit output generic instead of skill-specific

**Mitigation:** If agent discovery fails, file issue with Claude Code team documenting expected vs actual behavior. May need to add agents/ to plugin root or use different invocation syntax.

### Pitfall 2: Cross-Plugin Documentation Link Breaking

**What goes wrong:** `skills/create-plans/README.md:155` references `../create-agent-skills/` which moves to different plugin.

**Why it happens:** Phase 2 audit identified this cross-plugin reference. Phase 3 planned to fix it.

**How to avoid:**
- Verify Phase 3 fixed the link (should be plain text: "See extension-builder plugin")
- If not fixed, update during Phase 4 migration
- Document in verification phase

**Fix pattern:**
```markdown
# Before (broken after restructure):
See [create-agent-skills](../create-agent-skills/) for domain expertise

# After (works in modular structure):
See extension-builder plugin for domain expertise skill creation
```

### Pitfall 3: Relative Skill References in Agents

**What goes wrong:** Agents reference skill documentation using relative paths that break after migration.

**Why it happens:** Agent files reference best practices documents within create-agent-skills skill.

**Evidence from skill-auditor.md:**
```markdown
1. Read @skills/create-agent-skills/SKILL.md for overview
2. Read @skills/create-agent-skills/references/use-xml-tags.md
```

**Discovery:** Uses `@skills/` prefix, not relative paths like `../../skills/`. The `@` syntax likely resolves against install location or plugin root.

**How to avoid:**
- Verify `@skills/` prefix still resolves after migration
- Test agent execution that loads reference docs
- If broken, may need to update to `@./skills/` or absolute plugin paths

**Validation test:** Run `/audit-skill` on sample skill and verify agent loads all 6 reference documents listed in critical_workflow section.

### Pitfall 4: Partial Skill Directory Moves

**What goes wrong:** Moving SKILL.md separately from references/, templates/, workflows/ subdirectories breaks all relative path references.

**Why it happens:** Assumption that files can be moved independently because they're "just markdown."

**How to avoid:**
- Follow Phase 3 pattern: whole-directory git mv for skills
- Verify skill structure before moving: `ls -R skills/skill-name/`
- After move, verify structure preserved: `ls -R plugins/extension-builder/skills/skill-name/`

**Warning signs:**
- Skill references fail to load after migration
- Claude Code shows "file not found" errors for references
- Commands that invoke skills fail with missing resource errors

## Code Examples

Verified patterns from project context and Phase 3 experience:

### Complete Migration Script Pattern

```bash
#!/usr/bin/env bash
# Phase 4: Migrate extension-builder plugin

set -e  # Exit on error

echo "Creating extension-builder plugin structure..."
mkdir -p plugins/extension-builder/.claude-plugin
mkdir -p plugins/extension-builder/commands
mkdir -p plugins/extension-builder/agents
mkdir -p plugins/extension-builder/skills

echo "Moving audit commands (3 files)..."
git mv commands/audit-skill.md plugins/extension-builder/commands/audit-skill.md
git mv commands/audit-slash-command.md plugins/extension-builder/commands/audit-slash-command.md
git mv commands/audit-subagent.md plugins/extension-builder/commands/audit-subagent.md

echo "Moving creation commands (5 files)..."
git mv commands/create-agent-skill.md plugins/extension-builder/commands/create-agent-skill.md
git mv commands/create-hook.md plugins/extension-builder/commands/create-hook.md
git mv commands/create-meta-prompt.md plugins/extension-builder/commands/create-meta-prompt.md
git mv commands/create-slash-command.md plugins/extension-builder/commands/create-slash-command.md
git mv commands/create-subagent.md plugins/extension-builder/commands/create-subagent.md

echo "Moving heal-skill command (1 file)..."
git mv commands/heal-skill.md plugins/extension-builder/commands/heal-skill.md

echo "Moving auditor agents (3 files)..."
git mv agents/skill-auditor.md plugins/extension-builder/agents/skill-auditor.md
git mv agents/slash-command-auditor.md plugins/extension-builder/agents/slash-command-auditor.md
git mv agents/subagent-auditor.md plugins/extension-builder/agents/subagent-auditor.md

echo "Moving creation skills (6 directories with internal files)..."
git mv skills/create-agent-skills plugins/extension-builder/skills/create-agent-skills
git mv skills/create-hooks plugins/extension-builder/skills/create-hooks
git mv skills/create-mcp-servers plugins/extension-builder/skills/create-mcp-servers
git mv skills/create-meta-prompts plugins/extension-builder/skills/create-meta-prompts
git mv skills/create-slash-commands plugins/extension-builder/skills/create-slash-commands
git mv skills/create-subagents plugins/extension-builder/skills/create-subagents

echo "Creating plugin.json..."
cat > plugins/extension-builder/.claude-plugin/plugin.json << 'EOF'
{
  "name": "extension-builder",
  "description": "Build and audit Claude Code extensions: skills, commands, subagents, hooks, and MCP servers",
  "version": "1.0.0",
  "author": {
    "name": "Lex Christopherson",
    "email": "lex@glittercowboy.com"
  },
  "homepage": "https://github.com/glittercowboy/taches-cc-resources",
  "repository": "https://github.com/glittercowboy/taches-cc-resources",
  "license": "MIT",
  "keywords": ["extension", "builder", "skills", "commands", "subagents", "hooks", "mcp"]
}
EOF

git add plugins/extension-builder/.claude-plugin/plugin.json

echo "Verifying history preservation..."
git log --follow --oneline plugins/extension-builder/commands/audit-skill.md | head -3
git log --follow --oneline plugins/extension-builder/agents/skill-auditor.md | head -3
git log --follow --oneline plugins/extension-builder/skills/create-agent-skills/SKILL.md | head -3

echo "Verifying directory structure..."
ls -la plugins/extension-builder/commands/ | wc -l  # Should be 11 (9 files + . + ..)
ls -la plugins/extension-builder/agents/ | wc -l    # Should be 5 (3 files + . + ..)
ls -la plugins/extension-builder/skills/ | wc -l    # Should be 8 (6 dirs + . + ..)

echo "Migration complete. Review changes before committing."
```

### Agent Invocation Test Pattern

```bash
# After migration, validate command→agent invocation works
# Test 1: Audit skill command should invoke skill-auditor agent
claude /audit-skill skills/some-test-skill/SKILL.md

# Expected: Agent executes, loads reference docs, provides audit findings
# Failure modes:
#   - "Agent 'skill-auditor' not found"
#   - Generic audit without reading references
#   - Missing file errors for @skills/ references

# Test 2: Audit slash command should invoke slash-command-auditor agent
claude /audit-slash-command commands/some-test-command.md

# Expected: Agent executes with slash-command-specific evaluation
# Failure modes similar to Test 1

# Test 3: Create command should invoke skill
claude /create-agent-skill "Test skill for validation feature"

# Expected: create-agent-skills skill loads, executes workflow
# Failure modes:
#   - Skill not found
#   - References fail to load
#   - Templates not accessible
```

### Skill Reference Resolution Test

```bash
# Verify @skills/ prefix resolves correctly in agent context
# skill-auditor.md references:
#   @skills/create-agent-skills/SKILL.md
#   @skills/create-agent-skills/references/use-xml-tags.md
#   @skills/create-agent-skills/references/skill-structure.md
#   @skills/create-agent-skills/references/common-patterns.md
#   @skills/create-agent-skills/references/core-principles.md

# After migration, should resolve to:
#   plugins/extension-builder/skills/create-agent-skills/SKILL.md
#   plugins/extension-builder/skills/create-agent-skills/references/...

# Test by running audit and checking agent output for "read file" confirmations
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Root-level agents/ | Plugin-local agents/ | Phase 4 (2026-02) | Agent discovery scoped to plugin |
| Monolithic extension tools | Modular extension-builder plugin | Phase 4 (2026-02) | Users install only if building extensions |
| Implicit agent resolution | Plugin-scoped resolution (assumption) | Phase 4 (validation needed) | Potential discovery issues |

**Deprecated/outdated:**
- Root-level commands/, agents/, skills/ structure: Being replaced by plugins/* structure
- Monolithic installation: Being replaced by selective plugin installs

## Open Questions

1. **Does agent discovery work from plugin-local agents/ directory?**
   - What we know: Command→skill invocation proven in Phase 3 (planning, debugging plugins)
   - What's unclear: Whether commands can invoke agents from plugin-local `agents/` directory
   - Recommendation: Test immediately after migration using `/audit-skill` command. If fails, document behavior and coordinate with Claude Code team for resolution. This is STATE.md active concern.
   - Confidence: MEDIUM — No empirical evidence yet, but pattern similar to proven skill invocation

2. **Do @skills/ references resolve correctly in agents after migration?**
   - What we know: Agent files use `@skills/create-agent-skills/SKILL.md` syntax
   - What's unclear: Whether `@` prefix resolves against plugin root or install location after restructure
   - Recommendation: Test agent execution and verify all 6 reference documents load successfully
   - Confidence: MEDIUM — Syntax suggests path resolution, but specifics unknown

3. **Should heal-skill.md stay in extension-builder or move to separate plugin?**
   - What we know: heal-skill.md has no skill/agent dependencies (`allowed-tools: [Read, Edit, Bash]`)
   - What's unclear: Logical grouping — is it an extension tool or productivity tool?
   - Recommendation: Keep in extension-builder (tools for extension authors). Semantic fit with audit/create commands.
   - Confidence: LOW — User preference question, not technical requirement

4. **What is optimal commit granularity for Phase 4?**
   - What we know: Phase 3 used one commit per plugin (8 commits for 8 plugins)
   - What's unclear: Should Phase 4 be single commit (78 files) or split (commands, agents, skills)?
   - Recommendation: Single commit "feat(04): migrate extension-builder plugin (78 files)" for atomic rollback capability
   - Confidence: MEDIUM — Consistency with Phase 3 pattern suggests single commit, but large file count might justify splits

## Sources

### Primary (HIGH confidence)
- Phase 2 inventory: `.planning/phases/02-path-audit-and-inventory/02-01-INVENTORY.md` - Extension-builder file mapping (lines 126-206)
- Phase 3 research: `.planning/phases/03-independent-plugin-creation/03-RESEARCH.md` - Proven migration patterns
- Phase 3 verification: `.planning/phases/03-independent-plugin-creation/03-VERIFICATION.md` - Command→skill validation evidence
- Current command files: `commands/audit-*.md`, `commands/create-*.md` - Invocation patterns
- Current agent files: `agents/*-auditor.md` - Agent structure and reference resolution

### Secondary (MEDIUM confidence)
- Debugging plugin structure: `plugins/debugging/` - Working command→skill pattern in plugin context
- Planning plugin structure: `plugins/planning/` - Working command→skill pattern with complex skill
- Agent reference syntax: `agents/skill-auditor.md` lines 39-44 - `@skills/` prefix usage

### Tertiary (LOW confidence)
- Agent discovery mechanism: Not documented in accessible sources. Inferred from command→skill parallel.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH - Reusing Phase 3 proven tools (git mv, verification patterns)
- Architecture patterns: MEDIUM-HIGH - Command→skill proven, command→agent untested but similar
- Pitfalls: MEDIUM - Agent discovery is unknown variable, other patterns proven in Phase 3
- Migration mechanics: HIGH - Whole-directory for skills, individual for commands/agents (Phase 3 pattern)

**Research date:** 2026-02-09
**Valid until:** 90 days (plugin system v2.1.37 current, git behavior stable)

**Migration scope:**
- 1 plugin: extension-builder
- 78 files total: 9 commands + 3 agents + 6 skills (66 internal files)
- Largest plugin in restructure (more files than all Phase 3 plugins combined)
- Critical validation: Command→agent invocation pattern (untested in plugin context)
