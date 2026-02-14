# Phase 8: Repository Independence - Research

**Researched:** 2026-02-10
**Domain:** GitHub repository management, unfork operations, repository renaming, internal reference updates
**Confidence:** HIGH

## Summary

Phase 8 transforms the forked repository from glittercowboy/taches-cc-resources into an independent repository renamed to punk-skillz. This involves three distinct GitHub operations: (1) detaching from the fork network, (2) renaming the repository, and (3) updating all internal references. The research reveals these operations must be performed in a specific sequence to minimize disruption and preserve git history while updating metadata.

GitHub provides automatic redirects after renaming (with caveats), but the unfork operation permanently removes metadata like issues, PRs, and wiki content while preserving all git commits and history. The current repository has 9 plugin.json files, 1 marketplace.json, and 52 .planning/ markdown files that reference "taches-cc-resources" or "glittercowboy" and will need updates.

**Primary recommendation:** Perform operations in this sequence: (1) Update internal references on current branch, (2) Push to remote, (3) Unfork via GitHub UI, (4) Rename repository, (5) Update local git remotes. This order ensures references are updated before the repository identity changes.

## Standard Stack

### Core Tools

| Tool | Version | Purpose | Why Standard |
|------|---------|---------|-------------|
| GitHub Web UI | Current | Leave fork network, rename repository | Official GitHub interface for fork management |
| git CLI | 2.x+ | Update remotes, push changes | Standard version control tool |
| gh CLI | 2.x+ | Verify repository status | Official GitHub CLI |
| fd | Modern | Find files to update | Fast file finder for reference auditing |
| grep/ripgrep | Modern | Search file contents | Pattern matching for reference updates |

### Supporting Tools

| Tool | Version | Purpose | When to Use |
|------|---------|---------|-------------|
| sed | POSIX | Batch text replacement | Mass updates to structured fields |
| jq | 1.6+ | JSON manipulation | Update plugin.json files |

**Installation:**

No additional tools required - all are standard development environment tools.

## Architecture Patterns

### Recommended Operation Sequence

```
Current State: punk-dev-robot/taches-cc-resources (forked from glittercowboy/taches-cc-resources)
Target State: punk-dev-robot/punk-skillz (standalone repository)

Phase 1: Pre-Flight Preparation
├── Audit all references to old repo name
├── Identify files requiring updates
└── Prepare reference update script/checklist

Phase 2: Update Internal References
├── Update plugin.json files (9 files)
├── Update marketplace.json (1 file)
├── Update .planning/ artifacts (52 files) - OPTIONAL
├── Commit changes to gsd/v1.0-milestone
└── Push to remote

Phase 3: Unfork Repository
├── Navigate to Settings → Danger Zone
├── Click "Leave fork network"
├── Confirm understanding of consequences
└── Wait for operation to complete

Phase 4: Rename Repository
├── Navigate to Settings → Repository name
├── Change from "taches-cc-resources" to "punk-skillz"
├── Click "Rename"
└── Note: GitHub creates automatic redirects

Phase 5: Update Local Environment
├── Update local git remote URLs
├── Verify branch tracking
└── Test git operations (fetch, push)
```

### Pattern 1: Reference Update Strategy

**What:** Systematic update of all references to old repository names/URLs

**When to use:** Before performing GitHub operations (unfork/rename)

**Example:**

```bash
# Audit current references
grep -r "taches-cc-resources" . --exclude-dir=.git
grep -r "glittercowboy" . --exclude-dir=.git

# Update plugin.json files (9 files)
# Field updates:
# - author.email: Keep "lex@glittercowboy.com" (attribution) OR update to new maintainer
# - homepage: Update to punk-dev-robot/punk-skillz
# - repository: Update to punk-dev-robot/punk-skillz

# Update marketplace.json (1 file)
# Field updates:
# - owner.email: Keep original OR update to new maintainer
# - owner.name: Keep "Lex Christopherson" (attribution) OR update

# Update .planning/ artifacts (OPTIONAL - these are internal)
# Field updates:
# - References in PROJECT.md, REQUIREMENTS.md, STATE.md
# - References in phase RESEARCH.md, PLAN.md, SUMMARY.md files
```

**Critical decision:** Attribution vs. ownership

- **Keep original author fields:** Maintains attribution to Lex Christopherson (original creator)
- **Update to new maintainer:** Signals transfer of ownership and maintenance responsibility
- **Hybrid approach:** Keep author attribution, add new maintainer field if supported

### Pattern 2: Git Remote URL Update

**What:** Update local git configuration to point to renamed repository

**When to use:** After repository rename on GitHub

**Example:**

```bash
# Check current remote
git remote -v
# origin  git@github.com:punk-dev-robot/taches-cc-resources.git (fetch)
# origin  git@github.com:punk-dev-robot/taches-cc-resources.git (push)

# Update to new name
git remote set-url origin git@github.com:punk-dev-robot/punk-skillz.git

# Verify update
git remote -v
# origin  git@github.com:punk-dev-robot/punk-skillz.git (fetch)
# origin  git@github.com:punk-dev-robot/punk-skillz.git (push)

# Test connectivity
git fetch origin
git push origin gsd/v1.0-milestone
```

### Pattern 3: Plugin Marketplace Installation Impact

**What:** Understanding how repository rename affects existing and new plugin installations

**When to consider:** Planning the rename operation

**Key insights:**

```bash
# Current install syntax
claude plugin marketplace add punk-dev-robot/taches-cc-resources
claude plugin install thinking-models@punk-skillz

# After rename (GitHub redirects work)
claude plugin marketplace add punk-dev-robot/taches-cc-resources  # REDIRECTS to punk-skillz
claude plugin install thinking-models@punk-skillz  # Works (marketplace name unchanged)

# Updated install syntax (recommended)
claude plugin marketplace add punk-dev-robot/punk-skillz
claude plugin install thinking-models@punk-skillz  # Same - marketplace name was already punk-skillz
```

**Critical finding:** The marketplace name in marketplace.json is already "punk-skillz" - this is the identifier used in install commands (`@punk-skillz`), NOT the repository name. Repository rename has minimal impact on plugin installation since the marketplace identifier doesn't change.

### Anti-Patterns to Avoid

- **Renaming before updating references:** Creates confusion about which references are correct
- **Reusing original repo name:** Breaks GitHub redirects permanently - never create new "taches-cc-resources" repo
- **Forgetting local remote updates:** Local git operations fail with confusing errors
- **Assuming redirects last forever:** GitHub redirects work until original name is reused
- **Deleting .planning/ before operations:** Lose operational context if something goes wrong

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Fork network detection | Custom API calls | `gh repo view --json isFork,parent` | Official GitHub CLI handles auth, API versions |
| Bulk file reference updates | Manual editing | `fd` + `grep` + `sed` pipeline | Systematic, auditable, repeatable |
| Repository unfork | API hacks, mirror/delete scripts | GitHub UI "Leave fork network" button | Only officially supported method as of 2024+ |
| Git history preservation | Manual commit copying | Built-in unfork preserves all commits | Fork detachment maintains full git history |
| Redirect management | Custom redirect service | GitHub automatic redirects | Works for web, git operations, API calls |

**Key insight:** GitHub simplified unfork operations significantly. Older tutorials reference complex bare-clone mirror-push sequences, but modern GitHub (2024+) provides a one-click "Leave fork network" button in Settings → Danger Zone. Use the official UI method - it's simpler and officially supported.

## Common Pitfalls

### Pitfall 1: Losing Git History During Unfork

**What goes wrong:** Old tutorials suggest deleting fork and recreating, which can lose commit history or contribution graphs.

**Why it happens:** GitHub's unfork feature is relatively new (documented 2024+). Older resources predate this feature.

**How to avoid:** Use GitHub UI "Leave fork network" button - it preserves all git commit history and metadata while detaching from parent repository.

**Warning signs:**
- Tutorial mentions "delete repository and push to new repo"
- Instructions involve bare clones and mirror pushes
- Advice predates 2024

### Pitfall 2: Breaking GitHub Redirects

**What goes wrong:** Creating a new repository with the old name ("taches-cc-resources") permanently breaks all redirects.

**Why it happens:** GitHub redirects from old name to new name until old name is reused. Reusing the old name deletes the redirect.

**How to avoid:**
- Never create a new repository called "taches-cc-resources" in the future
- Document this constraint in project notes
- If name must be reused later, accept that old links will break

**Warning signs:**
- Considering "placeholder repo" with old name
- Planning to repurpose old name for different project
- Thinking redirects are permanent

### Pitfall 3: Forgetting Local Git Remote Updates

**What goes wrong:** After rename, `git fetch`, `git push` work (due to redirects) but show old repository name, causing confusion.

**Why it happens:** Git's remote configuration is local and doesn't auto-update when GitHub repository renames.

**How to avoid:**
- Immediately after rename: `git remote set-url origin NEW_URL`
- Verify with `git remote -v`
- Update all clones (development machine, CI/CD servers, etc.)

**Warning signs:**
- Git commands show old repo name in output
- Collaborators report confusion about correct repo URL
- Documentation/README shows old clone commands

### Pitfall 4: Updating References Before Understanding Scope

**What goes wrong:** Start mass-replacing "taches-cc-resources" without understanding what needs updating vs. what should be preserved.

**Why it happens:** Eager to "fix all references" without categorizing them first.

**How to avoid:**
- Audit first: `grep -r "taches-cc-resources" . --exclude-dir=.git > references.txt`
- Categorize references:
  - **Production code** (plugin.json, marketplace.json): MUST update
  - **Documentation** (README.md): SHOULD update
  - **Planning artifacts** (.planning/): OPTIONAL (internal context)
  - **Historical commit messages**: NEVER update (git history immutable)
- Update by category, not by text pattern

**Warning signs:**
- Find/replace across entire repository
- Not distinguishing between code and documentation references
- Attempting to rewrite git history

### Pitfall 5: Unclear Attribution After Fork Independence

**What goes wrong:** After updating repository references, unclear whether original author (Lex Christopherson) should remain in metadata fields.

**Why it happens:** Fork independence doesn't have a standard convention for attribution vs. ownership fields.

**How to avoid:**
- **Decision required:** Keep original author for attribution OR update to new maintainer
- **Recommended approach:** Keep original author name/email in plugin.json files (attribution), update README to clarify current maintainer
- **Alternative approach:** Add "forkedFrom" or "originalAuthor" field (non-standard but clear)
- Document decision in commit message

**Warning signs:**
- Mixed author fields (some updated, some not)
- No documentation explaining the choice
- Contributors unsure who to contact for issues

### Pitfall 6: Assuming Plugin Install Syntax Changes After Rename

**What goes wrong:** Expecting plugin install commands to break after repository rename.

**Why it happens:** Confusing repository name with marketplace name.

**How to avoid:**
- Understand: marketplace name (in marketplace.json "name" field) is the install identifier
- Current marketplace name: "punk-skillz" (already set)
- Repository name: "taches-cc-resources" (will change to "punk-skillz")
- Install syntax: `plugin-name@punk-skillz` (UNCHANGED after repo rename)

**Warning signs:**
- Planning to update documentation with new install commands
- Worrying about breaking existing installations
- Confusing `@punk-skillz` (marketplace name) with repository name

## Code Examples

Verified patterns from official sources and empirical testing:

### Check Fork Status

```bash
# Source: gh CLI documentation
gh repo view --json isFork,parent,owner,name

# Output example (current state):
# {
#   "isFork": true,
#   "name": "taches-cc-resources",
#   "owner": {
#     "login": "punk-dev-robot"
#   },
#   "parent": {
#     "name": "taches-cc-resources",
#     "owner": {
#       "login": "glittercowboy"
#     }
#   }
# }
```

### Audit Current References

```bash
# Source: Standard grep workflow
# Find all references to old repo name
grep -r "taches-cc-resources" . --exclude-dir=.git --exclude-dir=node_modules

# Find all references to original owner
grep -r "glittercowboy" . --exclude-dir=.git --exclude-dir=node_modules

# Count by file type
fd -e json -e md | xargs grep -l "taches-cc-resources" | wc -l
```

### Update plugin.json Files

```bash
# Source: Manual update pattern
# For each of 9 plugin.json files:
# plugins/thinking-models/.claude-plugin/plugin.json
# plugins/productivity/.claude-plugin/plugin.json
# plugins/planning/.claude-plugin/plugin.json
# plugins/debugging/.claude-plugin/plugin.json
# plugins/ralph/.claude-plugin/plugin.json
# plugins/expertise-ios/.claude-plugin/plugin.json
# plugins/expertise-macos/.claude-plugin/plugin.json
# plugins/expertise-n8n/.claude-plugin/plugin.json
# plugins/extension-builder/.claude-plugin/plugin.json

# Update homepage and repository fields:
# FROM: "homepage": "https://github.com/glittercowboy/taches-cc-resources"
# TO:   "homepage": "https://github.com/punk-dev-robot/punk-skillz"
# FROM: "repository": "https://github.com/glittercowboy/taches-cc-resources"
# TO:   "repository": "https://github.com/punk-dev-robot/punk-skillz"

# Keep or update author.email (decision required):
# OPTION 1 (attribution): "email": "lex@glittercowboy.com"
# OPTION 2 (ownership): "email": "your-email@example.com"
```

### Update marketplace.json

```bash
# Source: Current file at .claude-plugin/marketplace.json
# Update owner fields (decision required)

# Current structure:
# {
#   "name": "punk-skillz",  # ALREADY CORRECT - no change needed
#   "owner": {
#     "name": "Lex Christopherson",
#     "email": "lex@glittercowboy.com"
#   },
#   "plugins": [...]
# }

# OPTION 1 (keep attribution):
# Leave owner fields as-is - maintains credit to original creator

# OPTION 2 (transfer ownership):
# Update owner.name and owner.email to new maintainer
```

### Leave Fork Network (GitHub UI)

```
Source: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/detaching-a-fork

Prerequisites:
- Admin access to repository
- Understanding that operation is irreversible
- Acceptance that issues, PRs, wiki content are removed

Steps:
1. Navigate to repository on GitHub
2. Click "Settings" tab
3. Scroll to "Danger Zone" section
4. Click "Leave fork network" button
5. Read warning about permanent consequences
6. Click "I have read and understand these effects"
7. Click "Leave fork network" to confirm

Result:
- Repository becomes standalone (no longer shows "forked from glittercowboy/taches-cc-resources")
- All git commit history preserved
- All branches preserved
- Issues, PRs, wiki removed (none exist in this repo)
- Stars, watchers reset to 0
- Operation is permanent and irreversible
```

### Rename Repository (GitHub UI)

```
Source: https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository

Prerequisites:
- Admin access to repository
- Repository is standalone (unforked) or rename works regardless

Steps:
1. Navigate to repository on GitHub
2. Click "Settings" tab
3. Under "General" → "Repository name"
4. Change name from "taches-cc-resources" to "punk-skillz"
5. Click "Rename" button
6. Confirm the rename

Result:
- Repository URL changes from .../taches-cc-resources to .../punk-skillz
- GitHub creates automatic redirect from old URL to new URL
- Redirect works for: web UI, git clone/fetch/push, API calls
- Redirect persists until old name is reused for new repository
- GitHub Pages URL changes (not applicable to this project)
- GitHub Actions referencing this repo as action will break (not applicable)
```

### Update Local Git Remotes

```bash
# Source: Git documentation, GitHub rename docs

# Check current remote
git remote -v

# Update origin to new repository name
git remote set-url origin git@github.com:punk-dev-robot/punk-skillz.git

# Verify update
git remote -v

# Test fetch (should work immediately)
git fetch origin

# Test push (should work immediately)
git push origin gsd/v1.0-milestone
```

### Verify Plugin Installation After Changes

```bash
# Source: Claude Code plugin system

# Remove old marketplace registration (if exists)
claude plugin marketplace remove punk-dev-robot/taches-cc-resources

# Add marketplace with new repository name
claude plugin marketplace add punk-dev-robot/punk-skillz

# Verify marketplace registration
claude plugin marketplace list
# Should show:
# ❯ punk-skillz
#   Source: GitHub (punk-dev-robot/punk-skillz)

# Test plugin installation (should work - marketplace name unchanged)
claude plugin install thinking-models@punk-skillz

# Verify installation
claude plugin list | grep thinking-models
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Bare clone + mirror push to unfork | GitHub UI "Leave fork network" button | 2024 | Simpler, officially supported, one-click operation |
| Manual redirect management | Automatic GitHub redirects | Always existed | Git operations work transparently after rename |
| Update all git remotes manually | Redirects allow old URLs to work | Always existed | Can defer local remote updates (but shouldn't) |
| Assume plugin installs break after rename | Marketplace name is independent of repo name | Always true | Repository rename has no impact on install syntax |

**Deprecated/outdated:**
- **Bare clone method for unfork:** Old GitHub docs and Stack Overflow answers reference `git clone --bare` → delete fork → create new repo → `git push --mirror`. Modern GitHub (2024+) provides UI button that does this automatically.
- **GitHub Support ticket for unfork:** Older resources mention contacting GitHub Support to detach forks. This is no longer necessary - self-service UI option exists.
- **Worrying about contribution graphs:** Earlier unfork methods could break contribution graphs. Modern "Leave fork network" preserves all commit metadata and contribution history.

## Open Questions

1. **Author attribution vs. ownership in plugin.json files**
   - What we know: 9 plugin.json files contain `author.email: "lex@glittercowboy.com"`
   - What's unclear: Convention for fork independence - keep original author for attribution, or update to new maintainer?
   - Recommendation: **Keep original author** in plugin.json files (attribution to Lex Christopherson). Add note in README.md: "Originally created by Lex Christopherson (TÂCHES), currently maintained by [new maintainer name]." This preserves credit while clarifying current ownership.

2. **Treatment of .planning/ artifacts**
   - What we know: 52 markdown files in .planning/ reference "taches-cc-resources" and "glittercowboy"
   - What's unclear: Whether to update these internal planning documents or leave as historical context
   - Recommendation: **Update references in .planning/ artifacts** for consistency. These files aren't part of the plugin distribution (excluded from PRs per UPST-01), but updating them prevents confusion during future development. Can be done as separate commit.

3. **Order of operations: update references before or after GitHub operations?**
   - What we know: GitHub rename creates redirects, unfork preserves git history
   - What's unclear: Whether to update internal references before or after unfork/rename
   - Recommendation: **Update references BEFORE GitHub operations.** Sequence: (1) Update references + commit + push, (2) Unfork on GitHub, (3) Rename on GitHub, (4) Update local remotes. This ensures references are correct when the repository becomes independent, avoiding any interim state where repo is independent but references are wrong.

4. **README.md branding update scope**
   - What we know: README.md currently has "TÂCHES Claude Code Resources" header and "— TÂCHES" signature
   - What's unclear: Whether to rebrand README completely or maintain TÂCHES attribution
   - Recommendation: **Hybrid approach:** Keep "Originally created by TÂCHES (Lex Christopherson)" attribution in README, but update header to "punk-skillz: Claude Code Plugin Marketplace" to reflect new ownership. Update signature to "— punk-skillz (originally TÂCHES)." This respects original creator while establishing new identity.

5. **Impact on existing plugin installations**
   - What we know: Marketplace name is "punk-skillz" (unchanged), repository rename affects git URL only
   - What's unclear: Whether users who installed plugins from GitHub source need to reinstall
   - Recommendation: **No impact on existing installations.** Once plugins are installed to `~/.claude/plugins/`, they're independent of source repository. Users who have marketplace registered as `punk-dev-robot/taches-cc-resources` can continue using old URL (GitHub redirects work) or update to `punk-dev-robot/punk-skillz`. New installations work identically - install syntax `@punk-skillz` unchanged.

## Sources

### Primary (HIGH confidence)

- [GitHub Docs: Renaming a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository) - Official documentation on rename process, redirects, impacts
- [GitHub Docs: Detaching a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/detaching-a-fork) - Official documentation on leaving fork network (verified 2024+ feature)
- gh CLI repository view output - Empirical verification of current fork status
- grep output analysis - Empirical inventory of files requiring updates (9 plugin.json, 1 marketplace.json, 52 .planning/ files)
- Current marketplace.json - Verified marketplace name is already "punk-skillz"

### Secondary (MEDIUM confidence)

- [How to Unfork a GitHub Repository (codegenes.net)](https://www.codegenes.net/blog/how-to-un-fork-the-github-repository/) - Community documentation confirming GitHub UI method
- [Unfork Github Repo (ralphjsmit.com)](https://ralphjsmit.com/unfork-github-repo) - Tutorial confirming modern unfork process
- [Claude Code Plugin Marketplace docs](https://code.claude.com/docs/en/plugin-marketplaces) - Verified marketplace name vs. repository name independence
- [Rescuing Your Claude Conversations When You Rename Projects](https://curiouslychase.com/posts/rescuing-your-claude-conversations-when-you-rename-projects/) - Community insight on Claude Code behavior after renames

### Tertiary (LOW confidence)

- WebSearch results about GitHub rename impact - Cross-referenced with official docs for accuracy
- Community discussions about fork detachment - Dated information (pre-2024) about bare-clone method

## Metadata

**Confidence breakdown:**
- GitHub operations (unfork, rename): HIGH - Official documentation, empirically verified current fork status
- Reference update scope: HIGH - Empirical audit of current repository contents
- Plugin installation impact: HIGH - Verified marketplace.json shows marketplace name already "punk-skillz"
- Attribution conventions: MEDIUM - No industry standard for fork independence attribution
- Order of operations: MEDIUM - Logical analysis, but no official guidance on sequence

**Research date:** 2026-02-10
**Valid until:** 2026-03-10 (30 days - GitHub UI features are stable, but verify UI paths before execution)
