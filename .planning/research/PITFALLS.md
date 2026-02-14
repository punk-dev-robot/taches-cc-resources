# Plugin Restructuring Pitfalls

Research dimension: Critical mistakes in Claude Code plugin modularization projects.

**Context:** Brownfield restructuring of taches-cc-resources from monolithic to 9-plugin modular architecture.

---

## 1. Relative Path Resolution Breaking After Directory Moves

**The Problem:**
Skills use router patterns with relative paths to reference subdirectories (`references/`, `templates/`, `workflows/`). When the skill directory moves to a plugin subdirectory (e.g., `skills/create-plans/` → `plugins/taches:planning/skills/create-plans/`), these relative paths remain valid. BUT skills that reference OTHER skills or load domain expertise from `~/.claude/skills/expertise/` will break if they assume fixed paths.

**Specific Risk Areas:**
- **Domain expertise loading**: `debug-like-expert` and `create-plans` both do `ls ~/.claude/skills/expertise/` and `cat ~/.claude/skills/expertise/[domain]/references/*.md`
- **Cross-skill references**: Any skill that uses `@~/.claude/skills/[skill-name]/workflows/execute-phase.md` style references
- **Template references in workflow files**: Workflows that say "Use templates/loop.sh" without the full path

**Warning Signs:**
- Grep results show `~/.claude/skills/expertise/` hardcoded in multiple files
- Skills assume absolute paths to other skills (`~/.claude/skills/create-plans/workflows/`)
- Documentation references absolute paths that assume installation location

**Prevention Strategy:**
1. **Before split**: Grep for all absolute path references (`~/.claude/skills/`, `~/.claude/commands/`)
2. **Understand the path types**:
   - **Within-skill relative paths** (`references/`, `templates/`) - SAFE, these work from any plugin location
   - **Cross-skill absolute paths** (`~/.claude/skills/other-skill/`) - SAFE, these work regardless of source plugin
   - **Runtime skill discovery paths** (`ls ~/.claude/skills/expertise/`) - SAFE, looks at install location not source
3. **Test domain expertise loading**: Install ONLY planning plugin without expertise packs and verify graceful skip
4. **Test cross-references**: Verify that PLAN.md templates still correctly reference execution workflows

**Phase to Address:**
- Phase 2 (Path Audit) - Identify all path patterns
- Phase 3 (Update Configs) - Update any problematic paths
- Phase 5 (Integration Test) - Verify cross-plugin references work

---

## 2. marketplace.json Source Path Misconfiguration

**The Problem:**
The `marketplace.json` file has a `plugins[]` array where each entry has a `source` field pointing to the plugin directory. If these paths don't correctly resolve from the repo root, installation will silently fail or install empty plugins. Worse: paths might work locally but break when installed from GitHub because the install process clones the repo and resolves paths differently.

**Specific Risk Areas:**
- Forgetting that `source: "./plugins/taches:thinking-models"` must resolve from marketplace.json location (repo root)
- Copy-paste errors where multiple plugins point to same source
- Typos in directory names (e.g., `taches:planning` vs `taches-planning` vs `taches_planning`)
- Source paths missing the `./` prefix or using absolute paths

**Warning Signs:**
- `claude plugin install` succeeds but `/command` not found
- Plugin shows up in `claude plugin list` but has 0 commands/skills
- Local testing works but GitHub install fails
- Multiple plugins show identical command counts

**Prevention Strategy:**
1. **Consistent naming convention**: Decide early: colons, hyphens, or underscores? (Project uses `taches:name` format)
2. **Validate source paths before commit**:
   ```bash
   # For each source path in marketplace.json
   test -d "./plugins/taches:planning/.claude-plugin" || echo "MISSING"
   ```
3. **Test installation from clean state**:
   ```bash
   # Before finalizing
   rm -rf ~/.claude/plugins/taches-cc-resources*
   claude plugin marketplace add file:///absolute/path/to/repo
   claude plugin install taches:planning
   claude plugin list --verbose
   ```
4. **Verify each plugin.json is in the right place**: `plugins/[name]/.claude-plugin/plugin.json`

**Phase to Address:**
- Phase 3 (Update Configs) - Initial marketplace.json creation with correct paths
- Phase 5 (Integration Test) - Install each plugin individually and verify commands/skills appear
- Phase 6 (Meta-plugin Test) - Verify all-in-one install still works

---

## 3. Command Name Collisions Across Plugins

**The Problem:**
When splitting commands across multiple plugins, if two plugins have commands with identical names (e.g., both have `/help` or `/debug`), Claude Code's command resolution becomes unpredictable. The "last installed wins" or alphabetical precedence behavior varies by implementation. This is especially risky when creating the meta-plugin that installs all sub-plugins.

**Specific Risk Areas:**
- Generic command names that might be reused (though current project doesn't have this risk - all commands are well-namespaced)
- The `/create-plan` command in planning plugin vs any similar create commands elsewhere
- Future additions where someone creates a command without checking existing names across all plugins

**Warning Signs:**
- After installing multiple plugins, a command behaves differently than expected
- Commands work when one plugin is installed but fail when multiple are installed
- Error messages reference unexpected file paths for a known command

**Prevention Strategy:**
1. **Namespace commands by function**: Current structure is good (`/consider:*`, `/research:*`, `/debug`, etc.)
2. **Create command inventory**:
   ```bash
   # Extract all command names across plugins
   find plugins/*/commands -name "*.md" -exec basename {} .md \;
   ```
3. **Automated collision detection**:
   ```bash
   # Detect duplicates
   find plugins/*/commands -name "*.md" | xargs basename -s .md | sort | uniq -d
   ```
4. **Document command ownership**: README should clearly show which plugin provides which commands

**Phase to Address:**
- Phase 2 (Path Audit) - Create command inventory across all planned plugins
- Phase 3 (Update Configs) - Verify no collisions exist
- Phase 4 (Split Content) - Double-check as files are moved

---

## 4. Meta-plugin Dependency Order and Installation Failures

**The Problem:**
The `taches-cc-resources` meta-plugin lists all 9 sub-plugins as dependencies in its `marketplace.json`. If those plugin sources aren't accessible at install time (wrong paths, missing directories) or if there's a circular dependency, the entire meta-plugin install fails. Users expect `claude plugin install taches-cc-resources` to "just work" as it did before.

**Specific Risk Areas:**
- Meta-plugin's marketplace.json references sub-plugins that reference the meta-plugin (circular)
- Sub-plugin source paths relative to meta-plugin location instead of repo root
- Installing meta-plugin before sub-plugin directories exist in repo structure
- Version mismatches if sub-plugins have version numbers that don't align

**Warning Signs:**
- Meta-plugin install hangs or times out
- Install succeeds but only partial commands/skills available
- Error logs mention "plugin not found" for sub-plugins
- `claude plugin list` shows meta-plugin but not constituent plugins

**Prevention Strategy:**
1. **Meta-plugin as pure aggregator**: It should have ONLY marketplace.json, no content of its own
   ```
   plugins/taches-cc-resources/
     .claude-plugin/
       marketplace.json  # Lists all 9 plugins with source: "../taches:planning", etc.
       plugin.json       # Minimal metadata
   ```
2. **Source paths relative to marketplace.json location**:
   - Meta-plugin is at `plugins/taches-cc-resources/`
   - Sub-plugin at `plugins/taches:planning/`
   - Source path in meta-plugin: `"source": "../taches:planning"`
3. **Test install order**:
   - Test 1: Install meta-plugin first (should pull all sub-plugins)
   - Test 2: Install sub-plugin, then meta-plugin (should detect and not duplicate)
   - Test 3: Uninstall meta-plugin (should ask about removing sub-plugins or leave them)

**Phase to Address:**
- Phase 3 (Update Configs) - Design meta-plugin structure correctly
- Phase 5 (Integration Test) - Test meta-plugin installation extensively
- Phase 6 (Meta-plugin Test) - Dedicated testing phase for this exact scenario

---

## 5. Skills Router Pattern @-References Breaking

**The Problem:**
Several skills use the router pattern where `SKILL.md` routes to workflow files, and workflow files contain `@references/file.md` style references. These @ references are resolved relative to the workflow file's location. As long as the directory structure within a skill remains intact, this works. BUT if you accidentally break the skill's internal structure OR if documentation references files using absolute paths, things break silently.

**Specific Risk Areas:**
- PLAN.md templates that contain lines like:
  ```
  @~/.claude/skills/create-plans/workflows/execute-phase.md
  @~/.claude/skills/create-plans/templates/summary.md
  ```
- These absolute paths are in templates that GET COPIED to user projects
- After restructuring, these paths might point to the old locations

**Warning Signs:**
- Skills invoke correctly but referenced documents don't load
- User-generated PLAN.md files fail to find referenced files
- Error messages about "file not found" when running plans

**Prevention Strategy:**
1. **Grep for @-references with absolute paths**:
   ```bash
   grep -r "@~/.claude/skills/" plugins/*/skills/
   ```
2. **Distinguish reference types**:
   - **Within-skill references**: `@references/file.md` - SAFE
   - **Cross-skill references**: `@~/.claude/skills/other-skill/` - These need review
   - **Template-embedded references**: These get copied to user projects and MUST use installed paths
3. **Template-embedded references should use runtime paths**: Since templates get copied to user projects (like PLAN.md), they should reference the INSTALLED location (`~/.claude/skills/create-plans/...`) not the source location, and these should remain valid regardless of which plugin installed them
4. **Test with generated outputs**:
   - Generate a PLAN.md using create-plans
   - Move it to a test project
   - Run `/run-plan` and verify all @ references resolve

**Phase to Address:**
- Phase 2 (Path Audit) - Grep for all @-references and categorize them
- Phase 5 (Integration Test) - Test that generated plans work after restructuring

---

## 6. Auditor Agent References Breaking

**The Problem:**
Audit commands (`/audit-skill`, `/audit-slash-command`, `/audit-subagent`) invoke subagent files in the `agents/` directory. Commands contain `allowed-tools: Skill(subagent:skill-auditor)` or similar. After restructuring:
- The command moves to `plugins/taches:extension-builder/commands/audit-skill.md`
- The agent moves to `plugins/taches:extension-builder/agents/skill-auditor.md`
- The agent reference might break if Claude Code expects agents in a specific location

**Specific Risk Areas:**
- Agent name format: Is it `skill-auditor` or `subagent:skill-auditor`?
- Agent file location: Does Claude Code discover agents from plugin directory or only `~/.claude/agents/`?
- Cross-plugin agent invocation: If audit commands were in a separate plugin from agents, would that work?

**Warning Signs:**
- `/audit-skill` command runs but fails to invoke auditor agent
- Error message: "Agent not found: skill-auditor"
- Audit produces generic output instead of specialized agent output

**Prevention Strategy:**
1. **Clarify agent discovery mechanism**: Test whether agents MUST be in `~/.claude/agents/` or if plugin-installed agents work
2. **Keep agents with their commands**: Since auditors are only used by audit commands, they belong in the same plugin (extension-builder)
3. **Test agent invocation**:
   ```bash
   # After plugin install
   /audit-skill some-skill
   # Verify the auditor actually runs (look for auditor-specific language in output)
   ```
4. **Check agent reference format** in command files - ensure consistency with Claude Code's expectations

**Phase to Address:**
- Phase 2 (Path Audit) - Document current agent reference patterns
- Phase 4 (Split Content) - Keep agents and their commands together in extension-builder
- Phase 5 (Integration Test) - Test each audit command invokes its agent correctly

---

## 7. Domain Expertise Graceful Skip Not Actually Graceful

**The Problem:**
`create-plans` and `debug-like-expert` both scan for domain expertise with `ls ~/.claude/skills/expertise/ 2>/dev/null`. The `2>/dev/null` suppresses errors if the directory doesn't exist. BUT the skills then TRY to cat files from that directory. If the skills don't handle the "directory doesn't exist" case properly, they'll throw errors when expertise packs aren't installed.

**Specific Risk Areas:**
- Command: `cat ~/.claude/skills/expertise/[domain]/references/*.md 2>/dev/null`
  - If directory doesn't exist, this returns empty
  - But code might expect content and fail
- The skill might ASK which domain to load but then fail when trying to load it
- Error messages exposed to users make it seem like the plugin is broken

**Warning Signs:**
- Install planning plugin WITHOUT expertise packs
- Try to create a plan for a macOS app
- If skill crashes or shows error messages about missing files, the graceful skip is not graceful

**Prevention Strategy:**
1. **Review expertise loading code paths**:
   - Does the skill check if files exist before trying to read them?
   - Does it show error messages or silently skip?
2. **Test the "none installed" scenario explicitly**:
   ```bash
   # Remove expertise packs
   rm -rf ~/.claude/skills/expertise/
   # Try to use create-plans
   /create-plan
   # It should offer "None - proceed without domain expertise" and actually work
   ```
3. **Improve error handling**: If load fails, show user-friendly message:
   ```
   Domain expertise for [domain] not installed.
   Install taches:expertise-macos for macOS-specific guidance.
   Proceeding with general methodology...
   ```

**Phase to Address:**
- Phase 5 (Integration Test) - Test WITHOUT expertise packs installed
- Phase 7 (Documentation) - Document which plugins enhance which other plugins

---

## 8. README and Documentation Drift

**The Problem:**
The current README has installation instructions, command listings, and architecture descriptions that all assume a monolithic plugin. After restructuring, if the README isn't comprehensively updated, users will:
- Try to install commands that don't exist in the base plugin
- Not understand the modular structure
- Miss the fact that they can install only what they need

**Specific Risk Areas:**
- Installation section still shows single `claude plugin install taches-cc-resources`
- Command listings don't indicate which plugin provides which command
- Examples reference old directory structure
- Screenshots or diagrams show monolithic structure

**Warning Signs:**
- README says "27 commands" but main plugin only has 5
- Installation instructions don't mention the 9 plugin options
- Users on GitHub issues: "I installed the plugin but /consider:pareto doesn't exist"

**Prevention Strategy:**
1. **Complete README rewrite**, not just patches:
   - **Installation section**: Show both options (individual plugins OR all-in-one)
   - **Plugin catalog**: Table showing what each plugin contains
   - **Command reference**: Organized by plugin, with note of which plugin provides what
2. **Create decision flowchart**: Help users choose which plugins to install
   ```
   Want everything? → Install taches-cc-resources
   Just thinking models? → Install taches:thinking-models
   Building extensions? → Install taches:extension-builder
   ```
3. **Update inline code examples**: Any example that shows paths should reflect new structure
4. **Update commands' own help text**: If commands have descriptions referencing the plugin structure, update those too

**Phase to Address:**
- Phase 7 (Documentation) - Comprehensive README rewrite
- Phase 8 (Final Review) - Verify documentation matches implementation

---

## 9. Git History and File Moves Causing Attribution Loss

**The Problem:**
Using `git mv` incorrectly or moving files without proper Git handling causes Git to lose track of file history. Contributors who look at blame or history won't see the original author/context. This is more about maintainability than functionality, but it matters for open source upstream contributions.

**Specific Risk Areas:**
- Moving entire directory trees with `mv` instead of `git mv`
- Restructuring in multiple small commits vs one big reorganization commit
- Merge conflicts if working on a branch while upstream changes

**Warning Signs:**
- `git blame` shows restructuring commit author for all lines
- `git log --follow` doesn't correctly trace file history
- Upstream maintainer rejects PR because "history is mangled"

**Prevention Strategy:**
1. **Use `git mv` for all file moves**:
   ```bash
   git mv skills/create-plans plugins/taches:planning/skills/create-plans
   ```
2. **Single restructuring commit**: Do all directory moves in one commit with clear message:
   ```
   refactor: restructure into modular plugin architecture

   - Split monolithic plugin into 9 functional plugins
   - No content changes to implementations
   - Updated marketplace.json with plugin entries

   See .planning/research/PITFALLS.md for rationale
   ```
3. **Test history preservation**:
   ```bash
   git log --follow -- plugins/taches:planning/skills/create-plans/SKILL.md
   # Should show original commits from skills/create-plans/SKILL.md
   ```

**Phase to Address:**
- Phase 4 (Split Content) - Use `git mv` consistently
- Phase 8 (Final Review) - Verify history preservation before PR

---

## 10. Testing Only the Happy Path

**The Problem:**
It's tempting to test "install meta-plugin, verify all commands work, ship it." But the value of modular plugins is SELECTIVE installation. If you don't test installing plugins in various combinations and orders, you'll miss:
- Plugin B expects Plugin A to be installed first
- Installing plugins in wrong order causes conflicts
- Uninstalling one plugin breaks another
- Some combinations work but others don't

**Specific Risk Areas:**
- Only testing the meta-plugin install (defeats the purpose)
- Not testing "install just thinking-models" scenario
- Not testing "install planning WITHOUT expertise" scenario
- Not testing uninstall and reinstall cycles
- Not testing updates when plugins are already installed

**Warning Signs:**
- Community reports: "I installed planning but it keeps crashing"
- Investigation reveals they didn't install extension-builder first (but shouldn't need to!)
- Commands work in your test environment but not for users

**Prevention Strategy:**
1. **Create test matrix** BEFORE implementation:
   ```
   Test 1: Install meta-plugin (should get all 9)
   Test 2: Install thinking-models only
   Test 3: Install planning without expertise
   Test 4: Install planning WITH expertise-macos
   Test 5: Install debugging, verify expertise optional
   Test 6: Install extension-builder, test all audit commands
   Test 7: Install in wrong order (random), verify no errors
   Test 8: Uninstall meta-plugin, verify sub-plugins handled correctly
   ```
2. **Use fresh VM or container** for each test:
   ```bash
   docker run -it --rm ubuntu:latest
   # Install Claude Code
   # Run test scenario
   # Verify expected behavior
   # Exit and destroy container
   ```
3. **Automated smoke tests** (if possible):
   ```bash
   #!/bin/bash
   # For each plugin
   claude plugin install taches:thinking-models
   # Verify expected commands exist
   command -v consider:pareto || exit 1
   # Verify unexpected commands don't exist
   ! command -v debug || exit 1
   ```

**Phase to Address:**
- Phase 5 (Integration Test) - Create and execute test matrix
- Phase 6 (Meta-plugin Test) - Specific focus on various install combinations
- Phase 8 (Final Review) - Final smoke test before proposing upstream

---

## Cross-Cutting Concerns

### Version Management
- Should all plugins share the same version number?
- Or independent versioning (thinking-models v1.2, planning v2.0)?
- **Recommendation**: Start with synchronized versions (all 1.0.0), version independently after upstream accepts

### Changelog Management
- Monolithic CHANGELOG.md or per-plugin?
- **Recommendation**: Single CHANGELOG.md at root, organized by plugin

### License and Attribution
- Each plugin needs LICENSE file or just root?
- **Recommendation**: Root LICENSE applies to all, mention in each plugin.json

### Dependency Graphs
- Document which plugins enhance which other plugins
- **Recommendation**: ASCII art diagram in main README showing optional enhancement relationships

---

## Testing Checklist Template

Copy this for Phase 5 testing:

```markdown
## Plugin: taches:thinking-models
- [ ] Install standalone
- [ ] Verify 12 commands present
- [ ] Run /consider:pareto with test case
- [ ] Uninstall cleanly

## Plugin: taches:planning
- [ ] Install WITHOUT expertise
- [ ] Create plan for generic project (no domain)
- [ ] Verify graceful skip of domain loading
- [ ] Install WITH expertise-macos
- [ ] Create plan for macOS project
- [ ] Verify domain expertise loads
- [ ] Uninstall cleanly

## Plugin: taches:extension-builder
- [ ] Install standalone
- [ ] Run /audit-skill on test skill
- [ ] Verify auditor agent invokes
- [ ] Run /create-agent-skill to build new skill
- [ ] Verify created skill works
- [ ] Uninstall cleanly

## Meta-plugin: taches-cc-resources
- [ ] Fresh install (no plugins existing)
- [ ] Verify all 9 plugins installed
- [ ] Verify all 27 commands present
- [ ] Run sample command from each plugin
- [ ] Uninstall (decide: remove sub-plugins or keep?)

## Cross-plugin scenarios
- [ ] Install planning + debugging (both use expertise)
- [ ] Install expertise-macos
- [ ] Verify BOTH planning and debugging load it
- [ ] Uninstall expertise-macos
- [ ] Verify BOTH still work (graceful skip)
```

---

## Summary: Top 5 Highest-Risk Pitfalls

Based on likelihood × impact × difficulty to fix:

1. **marketplace.json source paths** - Will silently break installations, hard to debug
2. **Meta-plugin dependency configuration** - Affects backwards compatibility, main user flow
3. **Domain expertise graceful skip** - Affects primary features (planning/debugging), easy to miss in testing
4. **Testing only happy path** - Will cause field failures, defeats modularization purpose
5. **README documentation drift** - Affects all users, creates support burden

Address these with extra scrutiny in Phases 3, 5, 6, and 7.
