# Phase 1 Context: Multi-Plugin Validation

## Phase Boundary

**In Scope:**
- Validate that Claude Code's `marketplace.json` supports multiple plugin entries from a single repository
- Test individual plugin install syntax (colon-based naming: `taches:plugin-name`)
- Test meta-plugin with dependencies that installs all sub-plugins in one command
- Document actual vs expected behavior with logs/output as evidence

**Out of Scope:**
- Restructuring the real taches-cc-resources plugin
- Creating production plugin manifests
- Any changes to existing commands, skills, or agents
- Performance or UX considerations — this is a binary works/doesn't-work validation

## Requirements Covered

| Requirement | Description |
|-------------|-------------|
| VALD-01 | Multi-plugin marketplace.json installs individual plugins correctly from a single repo |
| VALD-02 | Plugin name format (taches:plugin-name or alternative) works with `claude plugin install` |
| VALD-03 | Meta-plugin installs all sub-plugins in a single command |

## Key Questions to Answer

1. Does `marketplace.json` with multiple `plugins[]` entries work at all?
2. What is the exact install syntax for individual plugins from a multi-plugin repo?
3. Does colon-separated naming (`taches:thinking-models`) work, or is a different convention required?
4. Can a meta-plugin declare dependencies on other plugins in the same repo?
5. What happens when you install a meta-plugin — do dependencies auto-install?
6. What does `claude plugin list` show after multi-plugin install?

## Test Repository Design

> **Claude's Discretion** — User deferred this decision.

Create a minimal test repository (or local test structure) with:
- 2-3 dummy plugins containing trivial commands (e.g., echo "hello from plugin-a")
- 1 meta-plugin declaring the others as dependencies
- A marketplace.json with entries for all plugins

The test plugins should be as minimal as possible — the goal is validating the mechanism, not building real functionality. A simple slash command per plugin that outputs its own name is sufficient proof.

## Install Semantics to Test

> **Claude's Discretion** — User deferred this decision.

Test matrix (at minimum):
1. Install individual plugin by name from multi-plugin repo
2. Install meta-plugin and verify all sub-plugins appear
3. Uninstall individual plugin and verify others remain
4. Re-install after uninstall
5. `claude plugin list` output at each stage

## Validation Evidence

> **Claude's Discretion** — User deferred this decision.

Document findings as structured output:
- Command run → expected result → actual result → pass/fail
- Capture terminal output or logs for each test case
- Include version of Claude Code used for testing

## Failure Handling

> **Claude's Discretion** — User deferred this decision.

If multi-plugin marketplace.json does not work as expected:
- Document exactly what failed and how
- Investigate alternative approaches (e.g., multiple marketplace.json files, nested repos)
- Capture any error messages verbatim
- Phase outcome becomes "mechanism not supported" — pivot criteria will be determined based on what's discovered
- Findings feed into re-evaluating the entire 8-phase roadmap

## Success Criteria (from Roadmap)

1. Test repository with 2+ dummy plugins installs successfully using marketplace.json
2. Individual plugin install command syntax works (understand colon semantics)
3. Meta-plugin with dependencies installs all sub-plugins in one command
4. Documentation exists showing actual install behavior vs hypothesized behavior

---
*Phase context captured: 2026-02-09*
*All implementation decisions marked as Claude's Discretion per user deferral*
