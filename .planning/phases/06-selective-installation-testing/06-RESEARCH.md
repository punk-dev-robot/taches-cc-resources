# Phase 6: Selective Installation Testing - Research

**Researched:** 2026-02-09
**Domain:** Claude Code plugin installation, testing, and validation
**Confidence:** HIGH

## Summary

Phase 6 validates the entire modular value proposition through comprehensive installation testing across multiple scenarios: individual plugin installs, plugin independence, graceful degradation when optional dependencies are missing, and command/skill/agent runtime discovery from plugin-installed locations. This is the critical proof that the restructuring from Phases 1-5 actually works in production.

The core technical challenge is validating behaviors that were designed but never tested in real plugin installation contexts: (1) expertise pack runtime discovery from `~/.claude/skills/expertise/` when installed via plugin vs. from source, (2) command→agent invocation when agents live inside installed plugins, and (3) graceful degradation when planning/debugging plugins cannot find expertise packs.

Research confirms that Claude Code provides robust CLI testing tools (`--plugin-dir`, `plugin validate`, `plugin install/uninstall`), but systematic test matrix execution is required because runtime discovery and cross-plugin optional dependencies have never been validated in this modular architecture.

**Primary recommendation:** Execute comprehensive test matrix using local marketplace testing, document all findings with CLI output evidence, and validate both "happy path" (everything works) and "graceful degradation" (missing dependencies handled cleanly) scenarios.

## Standard Stack

### Core Testing Tools

| Tool | Version | Purpose | Why Standard |
|------|---------|---------|--------------|
| `claude plugin validate` | Built-in CLI | Structural validation of plugin.json and marketplace.json manifests | Official Claude Code validation tool - catches schema errors before install |
| `claude --plugin-dir` | Built-in CLI | Load plugin from local directory without installation | Standard development testing pattern - enables rapid iteration without install/uninstall cycles |
| `claude plugin install` | Built-in CLI | Install plugin from marketplace | Primary user-facing install mechanism - must validate across all 9 plugins |
| `claude plugin uninstall` | Built-in CLI | Remove installed plugin | Critical for independence testing - verify uninstall doesn't affect other plugins |
| Local marketplace | Phase 1 validated | Add marketplace from local filesystem path | Proven in Phase 1 validation - enables testing without GitHub publishing |
| Bash scripting | System | Automate test matrix execution and output capture | Standard automation for repeatable testing |

### Supporting Tools

| Tool | Version | Purpose | When to Use |
|------|---------|---------|-------------|
| `ls ~/.claude/plugins/` | System | Verify plugin installation locations | Post-install verification - confirm files copied to user plugin directory |
| `ls ~/.claude/skills/` | System | Check expertise pack installation | Validate that expertise plugins install to correct runtime discovery location |
| `claude plugin list` | Built-in CLI | List all installed plugins with status | Pre/post test state verification - confirm clean baseline and changes |
| `claude plugin disable/enable` | Built-in CLI | Toggle plugin without uninstall | Optional for scope testing - not required for Phase 6 core validation |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Local marketplace | GitHub test repository | Local is faster for iteration, no network dependency, works offline |
| Manual CLI testing | Automated test framework | Manual provides better debugging visibility for first validation - automate later if needed |
| Full install testing | `--plugin-dir` only | Must test actual install behavior - `--plugin-dir` bypasses marketplace, install, and discovery mechanisms |

**Installation:**

No additional installation required - all tools are built into Claude Code CLI or standard system utilities.

## Architecture Patterns

### Recommended Test Structure

```
.planning/phases/06-selective-installation-testing/
├── 06-RESEARCH.md           # This document
├── 06-01-PLAN.md            # Test matrix execution plan
├── test-matrix.md           # Test case specifications (created during planning)
├── test-results/            # Evidence directory (created during execution)
│   ├── test-01-output.txt   # CLI output captures
│   ├── test-02-output.txt
│   └── screenshots/         # Visual evidence if needed
└── 06-VERIFICATION.md       # Final pass/fail assessment
```

### Pattern 1: Test Matrix Organization

**What:** Systematic enumeration of all test scenarios with pass/fail criteria

**When to use:** Testing complex systems with multiple interaction modes (individual installs, combinations, missing dependencies)

**Example:**

```markdown
## Test Matrix

| ID | Scenario | Setup | Action | Expected | Evidence |
|----|----------|-------|--------|----------|----------|
| T01 | Individual install - thinking-models | Clean state | Install thinking-models@punk-skillz | Installs without errors | install output + plugin list |
| T02 | Individual install - planning | Clean state | Install planning@punk-skillz | Installs without errors | install output + plugin list |
| T03 | Graceful degradation - planning without expertise | Only planning installed | Invoke create-plans | Works, reports no expertise found | skill execution output |
| T04 | Runtime discovery - planning with expertise-ios | Both installed | Invoke create-plans for iOS project | Loads iphone-apps expertise | skill execution with expertise loading |
| T05 | Plugin independence - uninstall | Multiple installed | Uninstall one plugin | Others remain functional | plugin list before/after |
```

### Pattern 2: Clean State Setup

**What:** Establish known baseline before each test to ensure reproducibility

**When to use:** Before every test that validates installation, uninstall, or discovery behavior

**Example:**

```bash
# Save current state
claude plugin list > pre-test-state.txt

# Uninstall test plugins if present
claude plugin uninstall thinking-models 2>/dev/null || true
claude plugin uninstall planning 2>/dev/null || true
claude plugin uninstall expertise-ios 2>/dev/null || true

# Verify clean state
ls ~/.claude/plugins/ | grep -E "(thinking-models|planning|expertise)" && echo "FAIL: Plugins still present" || echo "PASS: Clean state"
```

### Pattern 3: Evidence Capture

**What:** Capture CLI output and system state to document test results

**When to use:** For every test execution - provides proof for verification phase

**Example:**

```bash
# Test T01: Install thinking-models
echo "=== Test T01: Individual install - thinking-models ===" > test-01-output.txt
date >> test-01-output.txt
echo "" >> test-01-output.txt

echo "--- Pre-install state ---" >> test-01-output.txt
claude plugin list >> test-01-output.txt 2>&1
echo "" >> test-01-output.txt

echo "--- Installation ---" >> test-01-output.txt
claude plugin install thinking-models@punk-skillz >> test-01-output.txt 2>&1
EXITCODE=$?
echo "Exit code: $EXITCODE" >> test-01-output.txt
echo "" >> test-01-output.txt

echo "--- Post-install state ---" >> test-01-output.txt
claude plugin list >> test-01-output.txt 2>&1
ls ~/.claude/plugins/thinking-models* >> test-01-output.txt 2>&1

echo "--- Assessment ---" >> test-01-output.txt
if [ $EXITCODE -eq 0 ]; then
  echo "PASS: Installation succeeded" >> test-01-output.txt
else
  echo "FAIL: Installation failed with exit code $EXITCODE" >> test-01-output.txt
fi
```

### Pattern 4: Graceful Degradation Validation

**What:** Verify that skills work correctly when optional dependencies are missing, without errors or warnings

**When to use:** Testing planning and debugging plugins when expertise packs are not installed

**Example:**

```bash
# Test: Planning skill without expertise packs
# Expected: Skill works, reports "no expertise found", produces valid plan

# Ensure only planning plugin installed (no expertise)
claude plugin list | grep expertise && echo "FAIL: Expertise present" || echo "PASS: No expertise"

# Create test scenario
mkdir -p /tmp/test-planning
cd /tmp/test-planning
echo "# Test Project\nSimple test." > README.md

# Invoke planning skill and capture output
claude "Create a brief project plan for adding a login feature" > planning-output.txt 2>&1

# Verify graceful degradation
grep -i "expertise" planning-output.txt
grep -i "error" planning-output.txt && echo "FAIL: Errors present" || echo "PASS: No errors"
grep -i "warning" planning-output.txt && echo "FAIL: Warnings present" || echo "PASS: No warnings"
```

### Pattern 5: Runtime Discovery Validation

**What:** Verify that expertise packs install to `~/.claude/skills/expertise/` and are discovered by planning/debugging skills

**When to use:** Testing expertise plugin installation and cross-plugin optional dependencies

**Example:**

```bash
# Test: Expertise pack discovery after plugin install
# Expected: expertise-ios installs to ~/.claude/skills/expertise/iphone-apps/

# Install expertise plugin
claude plugin install expertise-ios@punk-skillz

# Verify installation location (this is the critical discovery test)
ls -la ~/.claude/skills/expertise/iphone-apps/ || echo "FAIL: Expertise not found at runtime location"

# Verify skill structure
ls ~/.claude/skills/expertise/iphone-apps/SKILL.md || echo "FAIL: SKILL.md missing"
ls ~/.claude/skills/expertise/iphone-apps/references/ || echo "FAIL: references/ directory missing"

# Test discovery from planning skill
cd /tmp/test-ios-project
touch Package.swift  # Create iOS project indicator
claude "Scan for available expertise packs" > discovery-output.txt 2>&1
grep "iphone-apps" discovery-output.txt || echo "FAIL: Expertise not discovered"
```

### Anti-Patterns to Avoid

- **Testing with --plugin-dir only:** This bypasses the actual installation mechanism and runtime discovery paths. Must test actual installs.
- **Assuming expertise location without verification:** The Phase 2 audit confirmed `~/.claude/skills/expertise/` is the runtime location, but plugins may install to a different staging location first. Must verify actual install behavior.
- **Not capturing exit codes:** Test scripts should capture and validate exit codes - silent failures are common in CLI tools.
- **Testing everything in one state:** Tests must start from clean states to isolate behaviors. Don't chain tests that depend on previous state without explicitly setting it up.
- **Ignoring stderr:** Error messages and warnings often appear on stderr. Capture both stdout and stderr (use `2>&1`).

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Plugin validation | Custom JSON schema validator | `claude plugin validate` | Official tool, knows exact schema including undocumented fields, matches install-time validation |
| Test marketplace | GitHub repository | Local directory marketplace (Phase 1 validated) | Faster iteration, no network dependency, works offline, no GitHub permissions needed |
| State verification | Custom plugin tracking | `claude plugin list` | Official source of truth, shows exact plugin state (enabled/disabled/scope) |
| Install automation | npm/pip package managers | Claude Code's native plugin install | Plugins are not npm packages - different installation mechanism, manifest format, and file structure |

**Key insight:** Claude Code has comprehensive built-in tooling for plugin development and testing. Custom tooling adds complexity without value and may drift from official behavior.

## Common Pitfalls

### Pitfall 1: Assuming Plugin Install Location

**What goes wrong:** Tests fail because they check wrong directory for installed plugin files

**Why it happens:** Plugins may have multiple stages: source location, cache location, install location. Phase 2 documented runtime discovery paths, but actual install paths need verification.

**How to avoid:**
1. Use `claude plugin list` to get plugin status (installed/enabled)
2. Use `ls ~/.claude/plugins/` to verify install location
3. For expertise packs, verify both plugin install AND runtime discovery location (`~/.claude/skills/expertise/`)
4. Document actual paths in test results for future reference

**Warning signs:** Tests pass with `--plugin-dir` but fail with actual install, expertise skills work from source but not from installed plugin

### Pitfall 2: Not Testing Clean State Scenarios

**What goes wrong:** Tests pass when run in sequence but fail when run individually, or vice versa

**Why it happens:** Previous test state affects subsequent tests. Plugin caching, filesystem state, or Claude Code's internal state persists between tests.

**How to avoid:**
1. Start each test from documented clean state (list what should/shouldn't be installed)
2. Uninstall test plugins before test if needed: `claude plugin uninstall plugin-name 2>/dev/null || true`
3. Clear caches if behavior seems inconsistent
4. Document required baseline in test case specification

**Warning signs:** Tests pass in one order but fail in another, intermittent failures, "works on my machine" issues

### Pitfall 3: Incomplete Graceful Degradation Validation

**What goes wrong:** Skill appears to work without dependencies, but actually produces degraded output, shows warnings, or has subtle failures

**Why it happens:** Absence of errors doesn't mean graceful degradation is working. Must verify positive behaviors (correct fallback messages, functional output) not just absence of crashes.

**How to avoid:**
1. Test both error presence (should be none) AND output quality (should be functional)
2. Verify graceful degradation messages are helpful: "No expertise found - proceeding with general methodology" not just silent behavior change
3. Check both stdout and stderr for warnings
4. Compare output quality with and without dependencies

**Warning signs:** Skills complete without errors but produce empty/minimal output, users report confusion about missing features, silent feature degradation

### Pitfall 4: Command→Agent Invocation Untested

**What goes wrong:** Commands that invoke agents work from source but fail when installed via plugin

**Why it happens:** Agent discovery mechanism may differ between source and installed contexts. Phase 4 documented this as untested (see Phase 04 Verification line 93-104). Claude Code may look for agents at specific paths.

**How to avoid:**
1. Test all 3 audit commands (`/audit-skill`, `/audit-slash-command`, `/audit-subagent`) from installed extension-builder plugin
2. Verify agent invocation works, not just command execution
3. Capture full execution output to confirm agent actually runs
4. If fails, document exact error for architectural decision (keep in plugin vs. global install vs. modify invocation)

**Warning signs:** Command runs but agent doesn't execute, "agent not found" errors, command completes but does nothing

### Pitfall 5: Success Criteria 5 Misinterpretation

**What goes wrong:** Attempting to validate "meta-plugin install gets all 9 plugins" when meta-plugin doesn't exist

**Why it happens:** Roadmap success criterion was written before Phase 1 validation proved dependencies are unsupported. Criterion needs reinterpretation.

**How to avoid:**
1. Recognize this criterion as "backwards compatibility" test, not literal meta-plugin test
2. Reinterpret as: "Installing all 9 plugins individually achieves same coverage as old monolithic install"
3. Validate: Can user install all 9 plugins? Do all 9 coexist without conflicts? Is total functionality equivalent to v0 monolith?
4. Document the reinterpretation in test plan and verification

**Warning signs:** Trying to create meta-plugin for this phase, confusion about why meta-plugin doesn't exist, attempting to implement dependencies field

## Code Examples

Verified patterns from official sources:

### Testing Plugin with --plugin-dir (Development Mode)

**Source:** Context7 query - anthropics/claude-code and code.claude.com/docs

```bash
# Test plugin during development without installing
claude --plugin-dir /home/kuba/dev/taches-cc-resources/plugins/thinking-models

# Ask question that should trigger plugin's commands
# Verify commands appear in /command list
# Verify skills are available

# Exit and restart Claude Code to reload after changes
```

**Note:** This is for development iteration, NOT for validating final install behavior. Must also test actual installation.

### Validating Plugin Manifest

**Source:** Context7 query - anthropics/claude-code

```bash
# Validate individual plugin manifest
claude plugin validate /home/kuba/dev/taches-cc-resources/plugins/thinking-models

# Validate marketplace manifest
claude plugin validate /home/kuba/dev/taches-cc-resources

# Expected output:
# ✔ Validation passed
# OR
# ⚠ Found N warnings: [list]
# ✔ Validation passed with warnings
# OR
# ✘ Validation failed: [errors]
```

**Note:** Warnings are acceptable (e.g., missing marketplace description). Failures are blockers.

### Adding Local Marketplace for Testing

**Source:** Phase 1 validation results, Context7 query - code.claude.com/docs

```bash
# Add marketplace from local filesystem
claude plugin marketplace add /home/kuba/dev/taches-cc-resources

# Verify registration
claude plugin marketplace list | grep punk-skillz

# Expected:
# ❯ punk-skillz
#   Source: Directory (/home/kuba/dev/taches-cc-resources)
```

**Note:** Marketplace remains registered even after uninstalling all its plugins (Phase 1 finding).

### Installing Plugin from Marketplace

**Source:** Phase 1 validation results, Context7 query - code.claude.com/docs

```bash
# Install specific plugin from marketplace
claude plugin install thinking-models@punk-skillz

# Verify installation
claude plugin list | grep thinking-models

# Expected output:
# ❯ thinking-models@punk-skillz
#   Version: 1.0.0
#   Scope: user
#   Status: ✔ enabled
```

**Note:** Default scope is `user`. Exit code 0 means success, 1 means failure.

### Uninstalling Plugin

**Source:** Phase 1 validation results, Context7 query - code.claude.com/docs

```bash
# Uninstall plugin (short name works)
claude plugin uninstall thinking-models

# Verify removal
claude plugin list | grep thinking-models || echo "Successfully removed"

# Expected:
# Successfully removed
# (exit code 0)
```

**Note:** Uninstall does not require `@marketplace` suffix - plugin name alone works.

### Testing Graceful Degradation

**Source:** Plugin code analysis - plugins/debugging/skills/debug-like-expert/SKILL.md:47

```bash
# Verify skill works without optional dependencies
# Example: debugging skill without expertise packs

# 1. List available expertise (should be empty or not include target domain)
ls ~/.claude/skills/expertise/ 2>/dev/null

# 2. Invoke debugging skill
claude "Debug this authentication error: [paste error]"

# 3. Verify skill executes without errors
# Expected: Skill runs, mentions "no expertise found", proceeds with general methodology
# NO errors or warnings should appear

# 4. Check output quality
# Expected: Still provides useful debugging guidance, just without domain-specific patterns
```

**Pattern from source:** `If no expertise skills found: Proceed without domain expertise (graceful degradation). The skill works fine with general debugging methodology.`

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Manual testing only | Automated test frameworks for skills | 2025-2026 | Skill testing frameworks emerging (AI Skill Market blog, Jan 2026), but manual testing still standard for initial validation |
| Test in production | Local `--plugin-dir` testing | Claude Code v2+ | Rapid iteration without install/uninstall cycles, but must still validate actual install |
| Exact output matching | Behavioral invariants testing | 2026 (AI era) | AI outputs are probabilistic - test for quality thresholds and safety boundaries, not exact matches |
| Unit tests for code | Evals for agent behavior | 2026 (Anthropic blog) | Multi-turn agent evaluations with grading logic - applies to complex skills |

**Deprecated/outdated:**
- **Dependencies field in plugin.json:** Completely unsupported as of Claude Code v2.1.37 (Phase 1 validation). Causes install failure with schema validation error.
- **Monolithic plugin architecture:** Modular marketplace.json with multiple plugins is now standard (validated Phase 1).
- **Colon syntax for marketplace installs:** `marketplace:plugin` does not work - must use `plugin@marketplace` (Phase 1 test 4).

## Open Questions

### 1. Expertise Pack Install Location

**What we know:**
- Phase 2 confirmed runtime discovery path is `~/.claude/skills/expertise/[domain]/`
- Expertise plugins contain `skills/expertise/[domain]/` in their source structure
- Planning/debugging skills scan `~/.claude/skills/expertise/` at runtime

**What's unclear:**
- Does Claude Code install `skills/` directory from plugin to `~/.claude/skills/` automatically?
- Or does it install to `~/.claude/plugins/expertise-ios/skills/` and symlink/copy to runtime location?
- Or is there a convention we're missing about how skills directories map to install locations?

**Recommendation:**
- Test actual install of expertise-ios plugin: `claude plugin install expertise-ios@punk-skillz`
- Verify both: `ls ~/.claude/plugins/` (plugin install location) AND `ls ~/.claude/skills/expertise/` (runtime discovery location)
- Document actual behavior in test results
- If runtime location is not populated, may need to restructure expertise plugins or add install hooks

### 2. Command→Agent Invocation Runtime

**What we know:**
- Phase 4 verified structural wiring exists (commands reference agents by name)
- Commands contain agent invocation in markdown content
- Agents exist in plugin's `agents/` directory
- This pattern has NEVER been tested in installed plugin context (Phase 4 verification line 93-104)

**What's unclear:**
- Does Claude Code discover agents from installed plugin's `agents/` directory?
- Or must agents be installed to a global location like `~/.claude/agents/`?
- Does the implicit invocation pattern work from plugin markdown files?

**Recommendation:**
- Test audit command invocation: `claude /audit-skill path/to/skill` after installing extension-builder
- Capture full output to see if agent executes or errors occur
- If fails: This becomes architectural decision requiring user input (Phase 4 noted this)
- Document findings for Phase 7 documentation and potential Phase 8 architectural changes

### 3. Multi-Plugin Coexistence Edge Cases

**What we know:**
- Phase 1 validated two plugins can be installed and uninstalled independently
- Phase 5 created 9 plugins with no file duplication
- No inter-plugin dependencies exist (all dependencies are optional runtime discovery)

**What's unclear:**
- Do all 9 plugins coexist without conflicts (namespace, command names, skill names)?
- Are there any hidden conflicts when all installed together vs. individually?
- Does install order matter?

**Recommendation:**
- Test "install all 9" scenario as part of Success Criterion 5 reinterpretation
- Verify: `claude plugin list` shows all 9 enabled, `/command` shows all commands, all skills accessible
- Test random uninstall order to ensure no hidden dependencies
- Document any conflicts found and resolution strategy

## Sources

### Primary (HIGH confidence)

- **Phase 1 Validation Results** (.planning/phases/01-multi-plugin-validation/01-VALIDATION-RESULTS.md) - Multi-plugin behavior, install syntax, dependencies unsupported
- **Phase 2 Verification** (.planning/phases/02-path-audit-and-inventory/02-VERIFICATION.md) - Runtime discovery paths, path reference safety
- **Phase 4 Verification** (.planning/phases/04-extension-builder-plugin/04-VERIFICATION.md) - Command→agent invocation untested concern (lines 93-104)
- **Phase 5 Verification** (.planning/phases/05-marketplace-configuration/05-VERIFICATION.md) - Marketplace structure, 9 plugins configured
- **Plugin Source Code Analysis**:
  - planning/skills/create-plans/SKILL.md (lines 201-210) - Expertise discovery pattern
  - debugging/skills/debug-like-expert/SKILL.md (lines 36-47) - Graceful degradation pattern
- **Context7 Query Results**: /anthropics/claude-code - Plugin testing with --plugin-dir, validation commands
- **Context7 Query Results**: /websites/code_claude - Plugin installation, marketplace management

### Secondary (MEDIUM confidence)

- **AI Skill Market Blog** (Jan 14, 2026) - Skill testing strategies, manual vs. automated approaches, behavioral invariants concept
- **Anthropic Engineering Blog** (Jan 9, 2026) - Agent evaluation patterns, multi-turn testing, grading logic
- **Kyle Stratis Guide** (Jan 21, 2026) - Claude Code best practices, development workflow patterns
- **Exa Search Results** - Graceful degradation pattern (MCP Hub skill), plugin dependency feature request (GitHub issue #9444)

### Tertiary (LOW confidence)

- **MCP Market** - Plugin test framework (third-party tool) - listed for awareness but not recommended over official tools
- **GitHub Issues** - Community problems and feature requests - informative but not authoritative for current behavior

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH - All tools are official Claude Code CLI built-ins, validated in Phase 1
- Architecture patterns: HIGH - Test matrix and evidence capture patterns are industry standard, adapted from official docs and Phase 1 methodology
- Pitfalls: MEDIUM-HIGH - Based on Phase 1-5 findings and logical inference, but some (expertise install location, agent invocation) are untested hypotheses pending Phase 6 validation
- Runtime discovery: MEDIUM - Phase 2 documented paths from source code, but actual install behavior needs validation
- Graceful degradation: HIGH - Pattern confirmed in source code (debugging/skills/debug-like-expert/SKILL.md:47)

**Research date:** 2026-02-09
**Valid until:** 2026-03-09 (30 days - plugin system is stable, but active development on Claude Code continues)

**Critical notes for planner:**
1. Success Criterion 5 about "meta-plugin install" must be reinterpreted - meta-plugin doesn't exist per Phase 1 decision
2. Expertise pack install location is hypothesis based on Phase 2 findings - needs validation in actual test
3. Command→agent invocation is explicitly marked as untested in Phase 4 - this is a known risk area requiring validation
4. All 9 plugins must be tested individually AND in combination to prove modular value proposition
5. Graceful degradation is critical - planning/debugging must work beautifully without expertise, not just "not crash"
