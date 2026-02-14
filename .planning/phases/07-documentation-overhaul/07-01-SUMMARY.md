---
phase: 07-documentation-overhaul
plan: 01
subsystem: documentation
tags: [readme, modular-architecture, plugin-system, cross-references]
dependency_graph:
  requires: [06-03]
  provides: [user-facing-docs]
  affects: [upstream-pr-readiness]
tech_stack:
  added: []
  patterns: [modular-plugin-documentation, selective-installation-guides]
key_files:
  created: []
  modified:
    - README.md
    - plugins/extension-builder/skills/create-meta-prompts/README.md
decisions:
  - "Documented actual skill count as 12 (not 11 as estimated in plan) - expertise packs add 3 skills"
  - "Used plain text reference instead of cross-plugin link for meta-prompting system (matches Phase 3 pattern)"
  - "Preserved TACHES branding and Philosophy section unchanged for brand consistency"
metrics:
  duration: 187
  completed: 2026-02-10T01:53:38Z
---

# Phase 07 Plan 01: Documentation Overhaul Summary

**Rewrite root README for modular plugin architecture and fix broken cross-references**

## What Was Built

Updated project documentation to reflect the validated modular plugin architecture from Phase 6, providing users with clear installation paths and accurate content descriptions for all 9 plugins.

### Task 1: Root README Rewrite

Completely restructured README.md for the modular plugin system:

**New sections:**
- **Available Plugins** table with 9 plugins, install commands, and accurate contents
- **Installation** section with selective (recommended) and install-all workflows
- **Command Namespacing** explanation for multi-plugin environments

**Updated sections:**
- **What's Inside**: Changed from "27 commands, 9 skills" to "39 commands, 12 skills, 3 agents across 9 installable plugins"
- **Commands**: Reorganized by plugin, added missing `/research:*` (8 commands) and `/ask-me-questions`
- **Skills**: Updated all links from `./skills/{name}/` to `./plugins/{plugin}/skills/{name}/`
- **Agents**: Updated all links from `./agents/` to `./plugins/extension-builder/agents/`

**Path corrections:**
- Fixed 39 command links: `./commands/X.md` → `./plugins/{plugin}/commands/X.md`
- Fixed 12 skill links: `./skills/{name}/` → `./plugins/{plugin}/skills/{name}/`
- Fixed 3 agent links: `./agents/` → `./plugins/extension-builder/agents/`
- All relative links now resolve to existing files (zero broken links verified)

**Removed:**
- Manual install section (cp commands) - no longer valid for modular structure

### Task 2: Fix Cross-Reference in create-meta-prompts README

Removed broken link `../../prompts/meta-prompting/` and replaced with plain text reference. The linked path doesn't exist in the modular structure, and cross-plugin documentation links are fragile.

**Approach:** Matches decision from Phase 3 (create-plans README) to use plain text for cross-plugin references.

## Deviations from Plan

### Auto-corrected Issues

**1. [Rule 1 - Accuracy] Skill count updated from 11 to 12**
- **Found during:** Task 1 file structure audit
- **Issue:** Plan specified 11 skills total, actual count is 12 (3 expertise packs + 1 planning + 1 debugging + 1 ralph + 6 extension-builder)
- **Fix:** Updated README "What's Inside" section to show correct count: "39 commands, 12 skills, 3 agents"
- **Files modified:** README.md
- **Commit:** 8d52af4

**2. [Rule 1 - Accuracy] Productivity plugin has 6 commands, not 5**
- **Found during:** Task 1 content verification
- **Issue:** Plan didn't account for all productivity commands when calculating table contents
- **Fix:** Verified actual count: create-prompt, run-prompt, add-to-todos, check-todos, whats-next, ask-me-questions = 6 commands
- **Files modified:** README.md (plugin table row)
- **Commit:** 8d52af4

## Verification Results

All Phase 7 success criteria verified:

### 1. Root README updated with modular plugin structure (DOCS-01, DOCS-03)
✓ Available Plugins section with 9-row table
✓ Each row has plugin name, description, install command, contents
✓ Installation section shows selective and all-plugins paths

### 2. Plugin descriptions match marketplace.json (DOCS-02)
✓ All 9 plugins have descriptions sourced directly from marketplace.json
✓ Example verified: "Mental models and research methodologies for structured analysis" matches marketplace.json exactly

### 3. Install commands for each plugin (Roadmap criteria 3)
✓ Plugin table has install command column using `claude plugin install <name>@punk-skillz` format
✓ Installation section explains the `@punk-skillz` suffix (marketplace name)

### 4. Broken cross-references fixed (Roadmap criteria 4)
✓ create-meta-prompts/README.md broken link removed
✓ Text reads naturally without the link

### 5. Dual installation workflows documented (Roadmap criteria 5)
✓ "Install Selectively (Recommended)" section with syntax explanation
✓ "Install All Plugins" section with 9 individual install commands

### Link Integrity
✓ Zero broken relative links (all paths verified to exist)
✓ No old-style paths remaining (all use `./plugins/{name}/` prefix)
✓ 20 occurrences of `@punk-skillz` (9 table + 9 install-all + 2 explanatory)

## Key Decisions

1. **Actual skill count is 12, not 11**: The expertise plugins each provide 1 skill (iOS, macOS, n8n), bringing total to 12. Updated documentation to reflect reality.

2. **Plain text reference for meta-prompting**: Removed broken cross-plugin link `../../prompts/meta-prompting/` in favor of plain text "the meta-prompting system". Cross-plugin docs links are fragile in the modular structure.

3. **Preserved Philosophy section verbatim**: Kept lines 1-13 of original README unchanged to maintain TACHES brand voice and "Dream big. Happy building." tone.

4. **No meta-plugin invented**: Installation section documents reality - install 9 plugins individually. Did not fabricate a non-existent meta-plugin for convenience.

## Files Modified

### README.md
- **Before**: Monolithic plugin documentation, 27 commands listed, broken links to old paths
- **After**: Modular architecture with plugin table, 39 commands, all links point to `./plugins/{name}/` structure
- **Changes**: +118 lines, -79 lines (net +39 lines)

### plugins/extension-builder/skills/create-meta-prompts/README.md
- **Before**: Broken link to `../../prompts/meta-prompting/` (path doesn't exist)
- **After**: Plain text reference "the meta-prompting system"
- **Changes**: 1 line modified

## Commits

| Task | Commit | Type | Files |
|------|--------|------|-------|
| 1 | 8d52af4 | docs | README.md |
| 2 | 967063c | fix | plugins/extension-builder/skills/create-meta-prompts/README.md |

## Impact

**User-facing:**
- Users can now discover all 9 plugins and their contents from the README
- Clear guidance on selective installation (recommended) vs. full installation
- All documentation links work correctly (no 404s when exploring via GitHub)
- Command namespacing behavior explained (avoids confusion when multiple plugins installed)

**Upstream PR readiness:**
- Documentation accurately reflects validated modular architecture (Phase 6)
- Install commands use correct `@punk-skillz` marketplace syntax (Phase 1)
- All cross-references between files work correctly (no broken links)
- README is now the source of truth for plugin contents and installation

**Technical:**
- Zero broken links in root README (verified programmatically)
- Descriptions sourced from marketplace.json (single source of truth)
- Documentation structure matches actual filesystem (plugins/{name}/ hierarchy)

## Metrics

- **Duration**: 3m 7s
- **Tasks completed**: 2/2
- **Files modified**: 2
- **Commits**: 2
- **Lines changed**: +119, -80 (net +39)

## Self-Check: PASSED

✓ README.md exists at /home/kuba/dev/taches-cc-resources/README.md
✓ plugins/extension-builder/skills/create-meta-prompts/README.md exists
✓ Commit 8d52af4 exists in git log
✓ Commit 967063c exists in git log
✓ Available Plugins section exists in README
✓ Plugin table has 9 data rows (verified via grep)
✓ No broken relative links (verified programmatically)
✓ No old-style paths without plugins/ prefix (verified via rg)
