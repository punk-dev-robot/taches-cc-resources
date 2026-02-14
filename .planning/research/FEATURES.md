# Multi-Plugin System Features Analysis

Research on plugin ecosystem features for modularizing taches-cc-resources into 9 independent plugins.

## Table Stakes Features

Features without which the modular architecture fundamentally fails. These are non-negotiable.

### 1. Independent Installation

**What:** Each plugin installs/uninstalls independently without affecting others.

**Why it's table stakes:** Core requirement for modular architecture. If users can't install just what they need, there's no point in splitting.

**Implementation complexity:** Low
- Each plugin needs its own plugin.json with metadata
- marketplace.json lists all plugins with independent source paths
- Claude Code plugin system already supports this pattern

**Dependencies:** None

**Validation:** Install taches:thinking-models alone, verify other plugins don't appear.

---

### 2. All-in-One Backwards Compatibility

**What:** `claude plugin install taches-cc-resources` installs all 9 plugins at once, maintaining existing behavior.

**Why it's table stakes:** Breaking existing installs violates brownfield constraint. Users who want everything shouldn't need 9 commands.

**Implementation complexity:** Medium
- Meta-plugin in marketplace.json that depends on all 9 plugins
- OR meta-plugin with source path pointing to root that installs everything
- Need to test which approach Claude Code plugin system supports

**Dependencies:** Independent installation (feature #1)

**Validation:** Fresh install of taches-cc-resources yields same result as current monolithic install.

---

### 3. Graceful Handling of Missing Optional Dependencies

**What:** Planning and debugging plugins work when expertise packs aren't installed, just skip domain loading.

**Why it's table stakes:** Hard dependencies between plugins defeat the purpose. Users installing just planning shouldn't face errors about missing iOS expertise.

**Implementation complexity:** Low
- Already implemented in current code (ls ~/.claude/skills/expertise/ with graceful skip)
- Just needs to continue working after restructuring

**Dependencies:** None

**Validation:** Install taches:planning without expertise packs, run /create-plan, verify no errors.

---

### 4. No Internal Path Breakage

**What:** All internal references (skill → reference, command → skill) resolve correctly from new locations.

**Why it's table stakes:** Basic functionality requirement. Broken paths = broken tools.

**Implementation complexity:** Medium-high
- All relative paths need auditing
- References to ~/.claude/skills/ and ~/.claude/commands/ need verification
- Template paths, workflow includes, reference loads all need updating

**Dependencies:** None

**Validation:** Execute every command/skill once, verify no file-not-found errors.

---

### 5. Single Source of Truth for Content

**What:** No duplicate files across plugins. Each command/skill/agent lives in exactly one plugin.

**Why it's table stakes:** Maintenance nightmare otherwise. Updates require N changes, version drift guaranteed.

**Implementation complexity:** Low (organizational discipline)
- Clear plugin boundaries established in PROJECT.md
- Move files, don't copy
- Verify no duplicates in final structure

**Dependencies:** None

**Validation:** Search for duplicate filenames across all plugin directories.

---

### 6. Semantic Versioning Per Plugin

**What:** Each plugin has its own version number, increments independently.

**Why it's table stakes:** Can't fix a bug in thinking-models without forcing updates to all 9 plugins. Independent versioning enables independent releases.

**Implementation complexity:** Low
- Each plugin.json gets its own version field
- Meta-plugin version tracks "bundle version" (optional)

**Dependencies:** Independent installation (feature #1)

**Validation:** Update one plugin version, verify others unchanged.

---

### 7. Clear Plugin Naming Convention

**What:** Consistent naming scheme across all plugins (taches:domain-name format).

**Why it's table stakes:** Discoverability. Users need to understand what each plugin does from its name alone.

**Implementation complexity:** Low (naming decision)
- Namespace prefix: taches: (already decided)
- Domain descriptors: thinking-models, research, planning, etc.
- Expertise plugins clearly marked: expertise-macos, expertise-ios

**Dependencies:** None

**Validation:** List marketplace.json, verify naming consistency and clarity.

---

## Differentiating Features

Features that make this a reference example for multi-plugin repos, but aren't required for basic functionality.

### 8. Plugin Dependency Declaration

**What:** Explicit declarations when plugins enhance each other (e.g., planning declares "enhanced by expertise-*").

**Why it's differentiating:** Most plugin systems have weak dependency signals. Strong declarations help users understand the ecosystem.

**Implementation complexity:** Medium
- Extend plugin.json schema with "enhancedBy" or "optionalDependencies" field
- Update README/descriptions to surface these relationships
- No enforcement (still graceful skip), just documentation

**Dependencies:** Independent installation (feature #1)

**Example:**
```json
{
  "name": "taches:planning",
  "enhancedBy": [
    "taches:expertise-macos",
    "taches:expertise-ios"
  ]
}
```

**Validation:** Read plugin.json files, verify relationships documented.

---

### 9. Plugin Discovery via Tags

**What:** Rich metadata tags enable filtering (e.g., "productivity", "meta-programming", "debugging").

**Why it's differentiating:** Helps users find related plugins. Enables future marketplace filtering.

**Implementation complexity:** Low
- Add tags/keywords array to each plugin.json
- Update marketplace.json metadata
- Document tag vocabulary

**Dependencies:** None

**Example tags:** productivity, thinking-frameworks, research, debugging, meta-programming, domain-expertise, code-generation

**Validation:** Search marketplace.json by tag, verify relevant plugins appear.

---

### 10. Installation Size Transparency

**What:** Each plugin reports file count and estimated size in description/metadata.

**Why it's differentiating:** Helps users make informed decisions. "12 commands, ~50KB" is more concrete than just "thinking models."

**Implementation complexity:** Low
- Script to count files and calculate sizes
- Add to plugin.json descriptions or custom metadata field
- Update on releases

**Dependencies:** None

**Validation:** Compare reported vs actual sizes after installation.

---

### 11. Plugin Isolation Testing

**What:** Automated tests verify each plugin works independently (no hidden dependencies).

**Why it's differentiating:** Most multi-plugin repos lack isolation testing. This proves the architecture works.

**Implementation complexity:** High
- CI pipeline that installs each plugin alone
- Smoke tests for each command/skill
- Matrix testing (all combinations of optional deps)

**Dependencies:** Independent installation (feature #1), graceful handling (feature #3)

**Validation:** CI passes with green checks for all 9 plugins in isolation.

---

### 12. Migration Guide for Existing Users

**What:** Documentation explaining how to transition from monolithic → modular install.

**Why it's differentiating:** Respect for existing users. Shows thoughtfulness about brownfield constraints.

**Implementation complexity:** Low (documentation)
- Identify what users currently have installed
- Recommend equivalent modular plugins
- Provide uninstall-old + install-new commands

**Dependencies:** All-in-one compatibility (feature #2)

**Example:**
```
If you currently use: taches-cc-resources
Keep using: taches-cc-resources (unchanged)
OR switch to: taches:thinking-models + taches:planning + ... (choose what you need)
```

**Validation:** Manual testing with real migration scenarios.

---

### 13. Cross-Plugin Usage Analytics (Opt-in)

**What:** Understanding which plugins are commonly installed together (no telemetry, just marketplace data).

**Why it's differentiating:** Informs future bundling decisions. "90% of planning users also install expertise-macos" suggests a bundle.

**Implementation complexity:** Out of scope (requires marketplace support)
- Requires Claude plugin marketplace infrastructure
- Not implementable in current project phase

**Dependencies:** Marketplace platform features

**Note:** Listed for completeness, but deferred to future.

---

### 14. Recommended Plugin Bundles

**What:** Pre-defined bundles for common workflows (e.g., "iOS Development" = planning + debugging + expertise-ios).

**Why it's differentiating:** Reduces decision paralysis. Users can install a curated set instead of evaluating 9 choices.

**Implementation complexity:** Low
- Document bundles in README
- Optional: Add bundle entries to marketplace.json if supported

**Dependencies:** Independent installation (feature #1)

**Example bundles:**
- Essential: thinking-models + productivity + research
- Developer: essential + extension-builder + planning + debugging
- iOS Developer: developer + expertise-ios
- macOS Developer: developer + expertise-macos

**Validation:** Follow bundle install instructions, verify expected behavior.

---

### 15. Plugin Changelogs Per Module

**What:** Each plugin maintains its own CHANGELOG.md tracking changes to that plugin only.

**Why it's differentiating:** Users who only install planning don't care about thinking-models changes. Focused changelogs = better UX.

**Implementation complexity:** Medium
- Split current CHANGELOG into 9 plugin-specific logs
- Maintain separation going forward
- Root CHANGELOG becomes meta-log or aggregator

**Dependencies:** Semantic versioning (feature #6)

**Validation:** Update one plugin, verify only its changelog changes.

---

## Anti-Features

Things to deliberately NOT build. Keep it simple.

### A1. Hard Dependencies Between Plugins

**Why anti-feature:** Defeats the purpose of modular architecture. If planning requires extension-builder, users can't install planning alone.

**Alternative:** Use graceful degradation (feature #3). Enhance when available, work without.

---

### A2. Dependency Resolution / Package Manager

**Why anti-feature:** Scope creep. Claude plugin system doesn't need this complexity. Graceful skipping handles the real requirement.

**Alternative:** Document optional relationships (feature #8), let users decide.

---

### A3. Plugin Versioning Constraints

**Why anti-feature:** "Planning v2.0 requires expertise-macos >= v1.5" adds complexity without value. Breaking changes should be rare.

**Alternative:** Keep plugins loosely coupled. Use feature detection, not version checks.

---

### A4. Custom Plugin Loader / Registry

**Why anti-feature:** Claude Code already has a plugin system. Don't reinvent it.

**Alternative:** Work within marketplace.json + plugin.json constraints.

---

### A5. Monorepo Build Orchestration

**Why anti-feature:** These are markdown files, not compiled code. No need for Lerna/Nx/Turborepo.

**Alternative:** Simple directory structure + CI scripts.

---

### A6. Plugin Marketplace / Discovery UI

**Why anti-feature:** Out of scope for this project. Claude Code owns the marketplace.

**Alternative:** Good README, clear naming (feature #7), tags (feature #9).

---

### A7. Plugin Configuration Files

**Why anti-feature:** Adds cognitive load. Users installing a plugin expect it to just work.

**Alternative:** Sensible defaults, no configuration needed.

---

### A8. Cross-Plugin Communication APIs

**Why anti-feature:** Over-engineering. Current approach (filesystem conventions like ~/.claude/skills/expertise/) works.

**Alternative:** Document conventions, rely on existing patterns.

---

### A9. Plugin Sandboxing / Isolation Enforcement

**Why anti-feature:** Claude Code doesn't provide sandboxing primitives. Skills run with full tool access.

**Alternative:** Document expected behavior, trust plugin authors (it's a curated marketplace).

---

### A10. Dynamic Plugin Loading / Hot Reload

**Why anti-feature:** Claude Code loads plugins at session start. Hot reload adds complexity without clear user value.

**Alternative:** Restart session after plugin changes (current behavior).

---

## Feature Dependencies

```
TABLE STAKES:
1. Independent Installation
   └─> 2. All-in-One Backwards Compatibility
   └─> 6. Semantic Versioning Per Plugin

3. Graceful Missing Dependencies (standalone)

4. No Path Breakage (standalone)

5. Single Source of Truth (standalone)

7. Clear Naming (standalone)

DIFFERENTIATING:
8. Plugin Dependency Declaration
   └─> requires: 1

9. Plugin Discovery Tags (standalone)

10. Installation Size Transparency (standalone)

11. Plugin Isolation Testing
    └─> requires: 1, 3

12. Migration Guide
    └─> requires: 2

13. Cross-Plugin Analytics (out of scope)

14. Recommended Bundles
    └─> requires: 1

15. Per-Plugin Changelogs
    └─> requires: 6
```

---

## Implementation Priority

### P0 (Must Have - Core Architecture)
1. Independent Installation
2. All-in-One Backwards Compatibility
3. Graceful Missing Dependencies
4. No Path Breakage
5. Single Source of Truth
7. Clear Naming

**Why:** These define the modular architecture. Without them, the split fails.

### P1 (Should Have - Quality & UX)
6. Semantic Versioning
9. Plugin Discovery Tags
12. Migration Guide
14. Recommended Bundles

**Why:** These make the system usable and maintainable. Can be added after P0.

### P2 (Nice to Have - Polish)
8. Plugin Dependency Declaration
10. Installation Size Transparency
15. Per-Plugin Changelogs

**Why:** These improve the experience but aren't critical for launch.

### P3 (Future / Out of Scope)
11. Plugin Isolation Testing (valuable but high effort)
13. Cross-Plugin Analytics (requires marketplace support)

---

## Success Criteria

**Table Stakes Validation:**
- [ ] Install each of 9 plugins independently, verify no errors
- [ ] Install taches-cc-resources meta-plugin, get all 9 plugins
- [ ] Install planning without expertise packs, verify graceful skip
- [ ] Execute all commands/skills, verify no path errors
- [ ] Search codebase for duplicate files, find none
- [ ] Each plugin has own version in plugin.json
- [ ] All plugins follow taches:* naming convention

**Differentiating Feature Validation:**
- [ ] Plugin dependency relationships documented in plugin.json
- [ ] Tags present in marketplace.json, enable filtering
- [ ] Migration guide in README with step-by-step instructions
- [ ] Recommended bundles documented with install commands

**Anti-Feature Validation:**
- [ ] No hard dependency enforcement in code
- [ ] No custom package manager scripts
- [ ] No version constraint checking
- [ ] No custom plugin loader beyond Claude Code's system

---

## References

This analysis draws on patterns from:

**Plugin Ecosystems Studied:**
- VSCode Extensions: Independent versioning, extension packs, optional dependencies
- npm/Node.js: Semantic versioning, peer dependencies, graceful degradation
- WordPress Plugins: Single-purpose plugins, plugin dependencies, bundles
- Obsidian Plugins: Community marketplace, tags, independent updates
- Babel Plugins: Composable transformations, preset bundles
- ESLint Plugins: Shareable configs, plugin dependencies

**Key Principles Applied:**
- Composability over monoliths
- Graceful degradation over hard dependencies
- Convention over configuration
- Documentation over enforcement
- Simplicity over comprehensiveness

**Project-Specific Constraints:**
- Brownfield restructuring (not greenfield)
- Upstream PR target (keep it mergeable)
- No content changes (structure only)
- Claude Code plugin system limitations
- Graceful expertise pack handling already proven

---

## Complexity Analysis

| Feature | Complexity | Effort | Risk |
|---------|-----------|--------|------|
| 1. Independent Installation | Low | 2-4h | Low - existing pattern |
| 2. All-in-One Compatibility | Medium | 4-8h | Medium - testing all scenarios |
| 3. Graceful Missing Deps | Low | 1-2h | Low - already works |
| 4. No Path Breakage | Medium-High | 8-16h | High - easy to miss edge cases |
| 5. Single Source of Truth | Low | 2-4h | Low - organizational only |
| 6. Semantic Versioning | Low | 1-2h | Low - metadata only |
| 7. Clear Naming | Low | 1h | Low - decision + update |
| 8. Dependency Declaration | Medium | 2-4h | Low - documentation enhancement |
| 9. Discovery Tags | Low | 1-2h | Low - metadata only |
| 10. Size Transparency | Low | 2-4h | Low - script + metadata |
| 11. Isolation Testing | High | 16-32h | Medium - CI setup + matrix |
| 12. Migration Guide | Low | 2-4h | Low - documentation |
| 13. Analytics | N/A | Out of scope | N/A |
| 14. Recommended Bundles | Low | 2-4h | Low - documentation |
| 15. Per-Plugin Changelogs | Medium | 4-8h | Low - split + maintain |

**Total Effort Estimate (P0 only):** 16-34 hours
**Total Effort Estimate (P0 + P1):** 22-46 hours
**Total Effort Estimate (All except P3):** 28-62 hours

---

*Research completed: 2026-02-09*
*Downstream: REQUIREMENTS.md (defines what we'll build from this analysis)*
