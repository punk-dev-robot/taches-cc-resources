---
phase: 08-repository-independence
plan: 01
subsystem: repository-metadata
tags: [metadata, branding, repository-independence]
dependency_graph:
  requires: []
  provides:
    - "Updated plugin metadata pointing to punk-dev-robot/punk-skillz"
    - "Rebranded README.md with punk-skillz identity"
    - "Removed original author/owner metadata"
  affects:
    - "All 9 plugin.json files"
    - "Marketplace.json"
    - "README.md"
tech_stack:
  added: []
  patterns: []
key_files:
  created: []
  modified:
    - ".claude-plugin/marketplace.json"
    - "plugins/thinking-models/.claude-plugin/plugin.json"
    - "plugins/productivity/.claude-plugin/plugin.json"
    - "plugins/planning/.claude-plugin/plugin.json"
    - "plugins/debugging/.claude-plugin/plugin.json"
    - "plugins/ralph/.claude-plugin/plugin.json"
    - "plugins/expertise-ios/.claude-plugin/plugin.json"
    - "plugins/expertise-macos/.claude-plugin/plugin.json"
    - "plugins/expertise-n8n/.claude-plugin/plugin.json"
    - "plugins/extension-builder/.claude-plugin/plugin.json"
    - "README.md"
decisions: []
metrics:
  duration: 170
  completed: 2026-02-10
---

# Phase 08 Plan 01: Repository Independence - Internal References Summary

Stripped author/owner metadata and updated all URLs to punk-dev-robot/punk-skillz in preparation for GitHub unfork.

## Objective

Update all internal references to prepare for repository independence. Update plugin metadata (URLs, remove author/owner fields) and rebrand README.md so the repository is in a clean state before GitHub unfork and rename operations (Plan 02).

## Tasks Completed

### Task 1: Update plugin.json and marketplace.json metadata (daa60ca)

**Action:** Updated all 9 plugin.json files and marketplace.json to remove author/owner metadata and update repository URLs.

**Changes:**
- Removed `author` field from all 9 plugin.json files
- Removed `owner` field from marketplace.json
- Updated `homepage` URL from `glittercowboy/taches-cc-resources` to `punk-dev-robot/punk-skillz` (9 files)
- Updated `repository` URL from `glittercowboy/taches-cc-resources` to `punk-dev-robot/punk-skillz` (9 files)

**Files modified:**
- `.claude-plugin/marketplace.json`
- `plugins/thinking-models/.claude-plugin/plugin.json`
- `plugins/productivity/.claude-plugin/plugin.json`
- `plugins/planning/.claude-plugin/plugin.json`
- `plugins/debugging/.claude-plugin/plugin.json`
- `plugins/ralph/.claude-plugin/plugin.json`
- `plugins/expertise-ios/.claude-plugin/plugin.json`
- `plugins/expertise-macos/.claude-plugin/plugin.json`
- `plugins/expertise-n8n/.claude-plugin/plugin.json`
- `plugins/extension-builder/.claude-plugin/plugin.json`

**Verification passed:**
- All plugin.json files valid JSON
- No `author` fields found (0 occurrences)
- No `owner` field in marketplace.json
- No `glittercowboy` references found (0 occurrences)
- All URLs point to `punk-dev-robot/punk-skillz` (18 matches: 2 per file × 9 files)

### Task 2: Rebrand README.md for punk-skillz (bbeae7d)

**Action:** Updated README.md to reflect punk-skillz branding while preserving attribution to original creator.

**Changes:**
- Header: `# TÂCHES Claude Code Resources` → `# punk-skillz`
- Subtitle: Updated to "A modular collection of Claude Code plugins for real workflows"
- Replaced Philosophy section with brief About section containing attribution to TÂCHES (Lex Christopherson)
- Removed TÂCHES signature line from footer
- All plugin documentation, installation commands, and technical content unchanged

**Verification passed:**
- Header is `# punk-skillz`
- Only 1 TÂCHES occurrence (in attribution)
- No signature line (`—TÂCHES`)
- No Philosophy section
- Attribution present: "Originally created by [TÂCHES (Lex Christopherson)](https://github.com/glittercowboy/taches-cc-resources)"

## Verification Results

All success criteria met:

1. ✓ 9 plugin.json files updated: no author field, URLs point to punk-dev-robot/punk-skillz
2. ✓ marketplace.json updated: no owner field, name remains "punk-skillz"
3. ✓ README.md rebranded: header is "punk-skillz", no TÂCHES signature, attribution preserved
4. ✓ All JSON files parse without errors
5. ✓ .planning/ directory unchanged

## Deviations from Plan

None - plan executed exactly as written.

## Outcome

Repository now has clean metadata pointing to punk-dev-robot/punk-skillz. All internal references updated in preparation for GitHub unfork (Plan 02). Original author attribution preserved in README.md About section.

**Ready for:** Phase 08 Plan 02 (GitHub unfork and repository rename operations)

## Self-Check: PASSED

**Created files:** None

**Modified files verified:**
- [x] .claude-plugin/marketplace.json exists and has no owner field
- [x] All 9 plugins/*/. claude-plugin/plugin.json exist with updated URLs
- [x] README.md exists with punk-skillz branding

**Commits verified:**
- [x] daa60ca: chore(08-01): update plugin metadata for repository independence
- [x] bbeae7d: docs(08-01): rebrand README for punk-skillz
