# Phase 3: Independent Plugin Creation - Research

**Researched:** 2026-02-09
**Domain:** Git history preservation, Claude Code plugin structure, file migration strategy
**Confidence:** HIGH

## Summary

Phase 3 restructures 145 files from 7 plugins (thinking-models, productivity, planning, debugging, ralph, expertise-ios, expertise-macos) using git mv to preserve history while establishing independent plugin directories with semantic versioning.

The technical challenge is twofold: (1) preserve git history across directory restructuring so `git log --follow` works for all files, and (2) maintain internal relative path references within skills that have complex subdirectory structures (references/, templates/, workflows/).

**Primary recommendation:** Use whole-directory git mv for skills, individual file git mv for commands/docs/agents. Create plugin.json files after migration. Validate using `git log --follow` on sample files and path resolution tests.

## Standard Stack

### Core Tools
| Tool | Version | Purpose | Why Standard |
|------|---------|---------|--------------|
| git mv | Git 2.x+ | Preserve file history across moves | Native git command, no alternatives |
| mkdir -p | coreutils | Create nested plugin directories | Standard Unix tool |
| semantic versioning | 1.0.0 | Initial plugin versions | Industry standard for versioning |

### Supporting Tools
| Tool | Version | Purpose | When to Use |
|------|---------|---------|-------------|
| git log --follow | Git 2.x+ | Verify history preservation | After each migration batch |
| rg (ripgrep) | Modern | Verify path references post-migration | After directory moves |
| Claude Code CLI | 2.1.37 | Validate plugin.json syntax | Before committing new plugins |

**Installation:**
All tools already available in standard Linux/macOS environment. No additional packages needed.

## Architecture Patterns

### Recommended Directory Structure

```
plugins/
├── thinking-models/
│   ├── .claude-plugin/
│   │   └── plugin.json
│   └── commands/
│       ├── consider/
│       │   ├── 10-10-10.md
│       │   └── [11 other thinking frameworks]
│       └── research/
│           └── [8 research methodologies]
├── productivity/
│   ├── .claude-plugin/
│   │   └── plugin.json
│   ├── commands/
│   │   ├── add-to-todos.md
│   │   └── [5 other productivity commands]
│   └── docs/
│       └── [3 supporting docs]
├── planning/
│   ├── .claude-plugin/
│   │   └── plugin.json
│   ├── commands/
│   │   ├── create-plan.md
│   │   └── run-plan.md
│   └── skills/
│       └── create-plans/
│           ├── SKILL.md
│           ├── README.md
│           ├── references/ [11 files]
│           ├── templates/ [8 files]
│           └── workflows/ [11 files]
├── debugging/
│   ├── .claude-plugin/
│   │   └── plugin.json
│   ├── commands/
│   │   └── debug.md
│   └── skills/
│       └── debug-like-expert/
│           ├── SKILL.md
│           └── references/ [5 files]
├── ralph/
│   ├── .claude-plugin/
│   │   └── plugin.json
│   ├── commands/
│   │   └── setup-ralph.md
│   └── skills/
│       └── setup-ralph/
│           ├── SKILL.md
│           ├── README.md
│           ├── references/ [5 files]
│           ├── templates/ [2 files]
│           └── workflows/ [4 files]
├── expertise-ios/
│   ├── .claude-plugin/
│   │   └── plugin.json
│   └── skills/
│       └── expertise/
│           └── iphone-apps/
│               ├── SKILL.md
│               ├── references/ [19 files]
│               └── workflows/ [6 files]
└── expertise-macos/
    ├── .claude-plugin/
    │   └── plugin.json
    └── skills/
        └── expertise/
            └── macos-apps/
                ├── SKILL.md
                ├── references/ [19 files]
                └── workflows/ [6 files]
```

### Pattern 1: Skill Directory Migration (Whole Directory Move)

**What:** Move entire skill directory as single unit to preserve internal structure

**When to use:** For all skill directories (create-plans, debug-like-expert, setup-ralph, expertise/iphone-apps, expertise/macos-apps)

**Why:** Skills contain 407+ relative path references (references/, templates/, workflows/) that would break if moved piecemeal

**Example:**
```bash
# Create target structure
mkdir -p plugins/planning/skills

# Move entire skill directory
git mv skills/create-plans plugins/planning/skills/create-plans

# Verify internal paths still resolve
# Before: skills/create-plans/SKILL.md references "references/scope-estimation.md"
# After: plugins/planning/skills/create-plans/SKILL.md references "references/scope-estimation.md"
# Path still resolves because directory structure preserved
```

**Evidence:** Phase 2 inventory identified 407 relative path occurrences across 64 skill files. All use patterns like `references/file.md`, `templates/file.md`, `workflows/file.md` relative to SKILL.md location.

### Pattern 2: Command File Migration (Individual File Move)

**What:** Move individual command files to new plugin command directories

**When to use:** For all 27 command files (20 in thinking-models, 6 in productivity, 2 in planning, 1 in debugging, 1 in ralph)

**Why:** Commands are single files with no internal structure. Individual moves preserve history while allowing flexible placement.

**Example:**
```bash
# Create target structure
mkdir -p plugins/thinking-models/commands/consider
mkdir -p plugins/thinking-models/commands/research

# Move individual commands
git mv commands/consider/10-10-10.md plugins/thinking-models/commands/consider/10-10-10.md
git mv commands/consider/5-whys.md plugins/thinking-models/commands/consider/5-whys.md
# ... repeat for all commands

# Verify history preservation
git log --follow plugins/thinking-models/commands/consider/10-10-10.md
# Should show full history from original location
```

### Pattern 3: Doc File Migration (Individual File Move)

**What:** Move individual documentation files to plugin docs directories

**When to use:** For productivity plugin docs (3 files: context-handoff.md, meta-prompting.md, todo-management.md)

**Why:** Docs are single files supporting specific commands. Individual moves preserve history.

**Example:**
```bash
# Create target structure
mkdir -p plugins/productivity/docs

# Move individual docs
git mv docs/todo-management.md plugins/productivity/docs/todo-management.md
git mv docs/meta-prompting.md plugins/productivity/docs/meta-prompting.md
git mv docs/context-handoff.md plugins/productivity/docs/context-handoff.md
```

### Pattern 4: Plugin Manifest Creation

**What:** Create .claude-plugin/plugin.json for each plugin after file migration

**When to use:** After all files moved for a plugin

**Why:** Git mv only works on tracked files. Plugin manifests don't exist yet, so create them fresh.

**Example:**
```json
{
  "name": "thinking-models",
  "description": "Mental models and research methodologies for structured analysis",
  "version": "1.0.0",
  "author": {
    "name": "Lex Christopherson",
    "email": "lex@glittercowboy.com"
  },
  "homepage": "https://github.com/glittercowboy/taches-cc-resources",
  "repository": "https://github.com/glittercowboy/taches-cc-resources",
  "license": "MIT",
  "keywords": ["thinking-models", "mental-models", "research", "analysis"]
}
```

**Critical fields:**
- `name`: Must match marketplace.json plugin name
- `description`: User-facing explanation of plugin purpose
- `version`: Start at 1.0.0 (semantic versioning)
- `author`, `homepage`, `repository`, `license`: Inherited from monolithic plugin.json

### Anti-Patterns to Avoid

- **Moving SKILL.md separately from subdirectories:** Breaks 407 relative path references. Always move entire skill directory.
- **Creating new directories without git mv:** Creates untracked directories. Use `mkdir -p` then `git mv` files into them.
- **Forgetting to verify history:** Don't assume git mv worked. Test with `git log --follow` on moved files.
- **Committing before verification:** Once committed, harder to fix broken paths. Verify first, commit second.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| File migration | Custom script to move files | git mv command | Preserves history metadata, handles renames correctly |
| Path verification | Manual checking | rg/grep for path patterns | Automated, comprehensive, catches edge cases |
| Semantic versioning | Custom version scheme | Standard semver 1.0.0 | Industry standard, clear expectations |
| Plugin manifest | Copy-paste with manual edits | Template + variable substitution | Reduces errors, ensures consistency |

**Key insight:** Git mv is the ONLY way to preserve history for moved files. Any custom solution (cp + git add + git rm) loses the rename tracking that makes `git log --follow` work.

## Common Pitfalls

### Pitfall 1: Partial Skill Directory Moves

**What goes wrong:** Moving SKILL.md separately from references/, templates/, workflows/ subdirectories breaks all relative path references.

**Why it happens:** Assumption that files can be moved independently because they're "just markdown."

**How to avoid:**
- Always use whole-directory git mv for skills
- Verify skill structure before moving: `ls -R skills/skill-name/`
- After move, verify structure preserved: `ls -R plugins/plugin-name/skills/skill-name/`

**Warning signs:**
- SKILL.md references fail to load after migration
- Claude Code shows "file not found" errors for references
- Commands that invoke skills fail with missing resource errors

### Pitfall 2: Git Mv Without Parent Directory Creation

**What goes wrong:** `git mv file.md plugins/new-plugin/file.md` fails if `plugins/new-plugin/` doesn't exist.

**Why it happens:** Git mv doesn't create parent directories automatically.

**How to avoid:**
```bash
# WRONG - fails if target directory doesn't exist
git mv commands/debug.md plugins/debugging/commands/debug.md

# RIGHT - create parent directories first
mkdir -p plugins/debugging/commands
git mv commands/debug.md plugins/debugging/commands/debug.md
```

**Warning signs:**
- Error: "fatal: renaming 'file' failed: No such file or directory"
- Error: "destination directory does not exist"

### Pitfall 3: Not Verifying History Preservation

**What goes wrong:** Assuming git mv preserved history without testing, then discovering later that `git log --follow` doesn't work.

**Why it happens:** Git mv usually works, but edge cases exist (large moves, renames during moves, filesystem issues).

**How to avoid:**
```bash
# After each migration batch, verify history
git log --follow plugins/planning/skills/create-plans/SKILL.md

# Should show commits from original location:
# - skills/create-plans/SKILL.md
# - Original creation commit
```

**Verification checklist:**
- [ ] Sample 3-5 files per plugin
- [ ] Test both recently modified and old files
- [ ] Verify full history visible, not just post-move commits

**Warning signs:**
- History only shows commits after migration
- Original creation commit missing
- File appears to have been created during migration

### Pitfall 4: Cross-Plugin Path References

**What goes wrong:** Relative path references that cross plugin boundaries break after restructuring.

**Why it happens:** Phase 2 identified 1 cross-plugin reference: `skills/create-plans/README.md:155` → `../create-agent-skills/`

**How to avoid:**
- Catalog cross-plugin references before migration (Phase 2 did this)
- Update or remove cross-plugin links during migration
- Document broken links in verification phase

**Warning signs:**
- Links that worked in monolithic structure now 404
- References to `../../` that escape plugin directory

**Fix for known issue:**
```markdown
# Before (in skills/create-plans/README.md):
See [create-agent-skills](../create-agent-skills/) for domain expertise

# After (in plugins/planning/skills/create-plans/README.md):
See extension-builder plugin for domain expertise skill creation
```

### Pitfall 5: Expertise Discovery Path Assumptions

**What goes wrong:** Assuming expertise discovery pattern `~/.claude/skills/expertise/` breaks after restructuring.

**Why it happens:** Misunderstanding of install-time vs runtime paths.

**How to avoid:** Understand the path resolution:
- **Source path:** `plugins/expertise-ios/skills/expertise/iphone-apps/SKILL.md`
- **Install path:** `~/.claude/plugins/expertise-ios/skills/expertise/iphone-apps/SKILL.md`
- **Discovery path:** `~/.claude/skills/expertise/iphone-apps/SKILL.md` (symlink or flattened)

**Evidence from Phase 2:** 105 occurrences of `~/.claude/` patterns all reference install location, not source. Safe across restructuring.

**Verification:** After restructure, discovery pattern `ls ~/.claude/skills/expertise/` must still work. This is installation behavior, not source structure.

## Code Examples

Verified patterns from project context:

### Complete Migration Script Pattern

```bash
#!/usr/bin/env bash
# Phase 3: Migrate thinking-models plugin

set -e  # Exit on error

# 1. Create plugin directory structure
echo "Creating thinking-models plugin structure..."
mkdir -p plugins/thinking-models/.claude-plugin
mkdir -p plugins/thinking-models/commands/consider
mkdir -p plugins/thinking-models/commands/research

# 2. Move commands using git mv
echo "Moving thinking framework commands..."
git mv commands/consider/10-10-10.md plugins/thinking-models/commands/consider/10-10-10.md
git mv commands/consider/5-whys.md plugins/thinking-models/commands/consider/5-whys.md
git mv commands/consider/eisenhower-matrix.md plugins/thinking-models/commands/consider/eisenhower-matrix.md
git mv commands/consider/first-principles.md plugins/thinking-models/commands/consider/first-principles.md
git mv commands/consider/inversion.md plugins/thinking-models/commands/consider/inversion.md
git mv commands/consider/occams-razor.md plugins/thinking-models/commands/consider/occams-razor.md
git mv commands/consider/one-thing.md plugins/thinking-models/commands/consider/one-thing.md
git mv commands/consider/opportunity-cost.md plugins/thinking-models/commands/consider/opportunity-cost.md
git mv commands/consider/pareto.md plugins/thinking-models/commands/consider/pareto.md
git mv commands/consider/second-order.md plugins/thinking-models/commands/consider/second-order.md
git mv commands/consider/swot.md plugins/thinking-models/commands/consider/swot.md
git mv commands/consider/via-negativa.md plugins/thinking-models/commands/consider/via-negativa.md

echo "Moving research methodology commands..."
git mv commands/research/competitive.md plugins/thinking-models/commands/research/competitive.md
git mv commands/research/deep-dive.md plugins/thinking-models/commands/research/deep-dive.md
git mv commands/research/feasibility.md plugins/thinking-models/commands/research/feasibility.md
git mv commands/research/history.md plugins/thinking-models/commands/research/history.md
git mv commands/research/landscape.md plugins/thinking-models/commands/research/landscape.md
git mv commands/research/open-source.md plugins/thinking-models/commands/research/open-source.md
git mv commands/research/options.md plugins/thinking-models/commands/research/options.md
git mv commands/research/technical.md plugins/thinking-models/commands/research/technical.md

# 3. Create plugin manifest
echo "Creating plugin.json..."
cat > plugins/thinking-models/.claude-plugin/plugin.json << 'EOF'
{
  "name": "thinking-models",
  "description": "Mental models and research methodologies for structured analysis",
  "version": "1.0.0",
  "author": {
    "name": "Lex Christopherson",
    "email": "lex@glittercowboy.com"
  },
  "homepage": "https://github.com/glittercowboy/taches-cc-resources",
  "repository": "https://github.com/glittercowboy/taches-cc-resources",
  "license": "MIT",
  "keywords": ["thinking-models", "mental-models", "research", "analysis"]
}
EOF

# 4. Stage new files
git add plugins/thinking-models/.claude-plugin/plugin.json

# 5. Verify history preservation
echo "Verifying history preservation..."
git log --follow --oneline plugins/thinking-models/commands/consider/10-10-10.md | head -5
git log --follow --oneline plugins/thinking-models/commands/research/competitive.md | head -5

echo "Migration complete. Review changes before committing."
```

### Skill Migration Pattern (Whole Directory)

```bash
# Planning plugin - skill with complex structure
mkdir -p plugins/planning/commands
mkdir -p plugins/planning/skills

# Move commands individually
git mv commands/create-plan.md plugins/planning/commands/create-plan.md
git mv commands/run-plan.md plugins/planning/commands/run-plan.md

# Move entire skill directory to preserve internal structure
git mv skills/create-plans plugins/planning/skills/create-plans

# Verify skill structure preserved
ls -R plugins/planning/skills/create-plans/
# Should show: SKILL.md, README.md, references/, templates/, workflows/

# Verify history on skill root
git log --follow plugins/planning/skills/create-plans/SKILL.md
```

### Expertise Plugin Migration Pattern

```bash
# expertise-ios - nested directory structure
mkdir -p plugins/expertise-ios/skills/expertise

# Move entire expertise subdirectory
git mv skills/expertise/iphone-apps plugins/expertise-ios/skills/expertise/iphone-apps

# Verify nested structure preserved
ls -R plugins/expertise-ios/skills/expertise/iphone-apps/
# Should show: SKILL.md, references/, workflows/

# Create plugin manifest
mkdir -p plugins/expertise-ios/.claude-plugin
cat > plugins/expertise-ios/.claude-plugin/plugin.json << 'EOF'
{
  "name": "expertise-ios",
  "description": "iOS app development expertise pack with SwiftUI patterns",
  "version": "1.0.0",
  "author": {
    "name": "Lex Christopherson",
    "email": "lex@glittercowboy.com"
  },
  "homepage": "https://github.com/glittercowboy/taches-cc-resources",
  "repository": "https://github.com/glittercowboy/taches-cc-resources",
  "license": "MIT",
  "keywords": ["expertise", "ios", "swift", "swiftui", "mobile"]
}
EOF

git add plugins/expertise-ios/.claude-plugin/plugin.json
```

### History Verification Pattern

```bash
# Verify history preservation across different file types

# Command file
git log --follow --oneline plugins/thinking-models/commands/consider/10-10-10.md
# Expected: Shows commits from commands/consider/10-10-10.md

# Skill root
git log --follow --oneline plugins/planning/skills/create-plans/SKILL.md
# Expected: Shows commits from skills/create-plans/SKILL.md

# Skill subdirectory file
git log --follow --oneline plugins/planning/skills/create-plans/references/scope-estimation.md
# Expected: Shows commits from skills/create-plans/references/scope-estimation.md

# Doc file
git log --follow --oneline plugins/productivity/docs/todo-management.md
# Expected: Shows commits from docs/todo-management.md
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Monolithic plugin | Multi-plugin marketplace | 2026-02 (Phase 1 validation) | Users install only needed tools |
| Copy files, lose history | git mv preserves history | Standard practice | HIST-01, HIST-02 requirements |
| Flat command structure | Nested plugin/commands structure | Claude Code 2.x | Better organization, clearer boundaries |
| Manual versioning | Semantic versioning in plugin.json | Plugin system standard | Clear version communication |

**Deprecated/outdated:**
- Meta-plugin with dependencies: Field rejected by Claude Code 2.1.37 (Phase 1 discovery). Modular-only approach adopted.

## Open Questions

1. **What is the optimal commit granularity?**
   - What we know: Git mv works best when related files move together
   - What's unclear: Should each plugin be a separate commit, or batch all migrations into one commit?
   - Recommendation: One commit per plugin for easier rollback if issues found. Example: "feat(03): migrate thinking-models plugin"

2. **Should expertise-n8n placeholder be migrated?**
   - What we know: Phase 2 identified 1 file (SKILL-SPEC.yaml) that's a build specification, not functional skill
   - What's unclear: Does it belong in Phase 3 or should it wait until skill is actually built?
   - Recommendation: Migrate as expertise-n8n plugin with plugin.json noting "specification only, not yet implemented"

3. **How to handle the cross-plugin doc link in create-plans/README.md?**
   - What we know: Line 155 references `../create-agent-skills/` which moves to extension-builder plugin (Phase 4)
   - What's unclear: Fix during Phase 3 or defer to Phase 7 (documentation overhaul)?
   - Recommendation: Fix during Phase 3 by changing to plain text: "See extension-builder plugin for domain expertise skill creation"

## Sources

### Primary (HIGH confidence)
- Phase 2 inventory: `.planning/phases/02-path-audit-and-inventory/02-01-INVENTORY.md` - Complete file mapping and path reference audit
- Phase 1 validation: `.planning/phases/01-multi-plugin-validation/01-VALIDATION-RESULTS.md` - Confirmed multi-plugin support, syntax validation
- Current plugin structure: `.claude-plugin/plugin.json` - Existing manifest format
- Requirements: `.planning/REQUIREMENTS.md` - STRC-01, STRC-02, STRC-05, HIST-01, HIST-02 definitions

### Secondary (MEDIUM confidence)
- Git documentation (assumed stable): git mv behavior, --follow flag, history preservation mechanics
- Semantic versioning standard: 1.0.0 as initial release version

### Tertiary (LOW confidence)
- None - all findings based on project artifacts and git standard behavior

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH - Git mv is standard, well-documented tool with stable behavior
- Architecture patterns: HIGH - Derived from Phase 2 inventory analysis of actual codebase structure
- Pitfalls: HIGH - Based on Phase 2 path audit findings and known git mv edge cases
- Migration strategy: HIGH - Whole-directory for skills (407 relative paths), individual for commands/docs

**Research date:** 2026-02-09
**Valid until:** 90 days (git behavior stable, plugin system v2.1.37 current)

**Migration scope:**
- 7 plugins: thinking-models, productivity, planning, debugging, ralph, expertise-ios, expertise-macos
- 145 files total: 27 commands, 5 skills (create-plans, debug-like-expert, setup-ralph, expertise/iphone-apps, expertise/macos-apps), 3 docs
- NOT included: extension-builder (Phase 4 - 78 files with command→agent dependencies)
- NOT included: expertise-n8n (1 file, unbuilt specification - see Open Questions)
