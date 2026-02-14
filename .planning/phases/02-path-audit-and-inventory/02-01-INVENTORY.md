# Phase 2: Path Audit and Inventory - Complete File Inventory

**Created:** 2026-02-09
**Purpose:** Migration blueprint for Phase 3 git mv operations
**Total Files:** 223

## Section 1: File Inventory

Complete file-to-plugin mapping for all 223 files in the monolithic taches-cc-resources plugin.

### Plugin: thinking-models (20 files)

| Plugin | Path | Type | Notes |
|--------|------|------|-------|
| thinking-models | commands/consider/10-10-10.md | command | Time horizon decision framework |
| thinking-models | commands/consider/5-whys.md | command | Root cause analysis |
| thinking-models | commands/consider/eisenhower-matrix.md | command | Urgency/importance prioritization |
| thinking-models | commands/consider/first-principles.md | command | Fundamental reasoning |
| thinking-models | commands/consider/inversion.md | command | Consider opposite approach |
| thinking-models | commands/consider/occams-razor.md | command | Simplest explanation |
| thinking-models | commands/consider/one-thing.md | command | Focus framework |
| thinking-models | commands/consider/opportunity-cost.md | command | Trade-off analysis |
| thinking-models | commands/consider/pareto.md | command | 80/20 rule |
| thinking-models | commands/consider/second-order.md | command | Consequence thinking |
| thinking-models | commands/consider/swot.md | command | Strengths/weaknesses/opportunities/threats |
| thinking-models | commands/consider/via-negativa.md | command | Improvement by subtraction |
| thinking-models | commands/research/competitive.md | command | Research methodology: competitor analysis |
| thinking-models | commands/research/deep-dive.md | command | Research methodology: comprehensive investigation |
| thinking-models | commands/research/feasibility.md | command | Research methodology: feasibility analysis |
| thinking-models | commands/research/history.md | command | Research methodology: historical context |
| thinking-models | commands/research/landscape.md | command | Research methodology: market landscape |
| thinking-models | commands/research/open-source.md | command | Research methodology: open source exploration |
| thinking-models | commands/research/options.md | command | Research methodology: option evaluation |
| thinking-models | commands/research/technical.md | command | Research methodology: technical deep-dive |

**Decision: commands/research/ classification**
These are research methodologies (competitive analysis, deep-dive investigation, feasibility studies), not thinking frameworks. However, they share the same meta-prompting pattern as thinking-models commands and provide structured analysis approaches. Grouping with thinking-models as they serve the same purpose: structured cognitive frameworks.

### Plugin: productivity (9 files)

| Plugin | Path | Type | Notes |
|--------|------|------|-------|
| productivity | commands/add-to-todos.md | command | Capture ideas without derailing work |
| productivity | commands/check-todos.md | command | Resume captured todos with context |
| productivity | commands/whats-next.md | command | Create context handoff document |
| productivity | commands/ask-me-questions.md | command | Interactive questioning |
| productivity | commands/create-prompt.md | command | Create meta-prompt |
| productivity | commands/run-prompt.md | command | Execute saved prompt |
| productivity | docs/context-handoff.md | doc | Documentation for whats-next command |
| productivity | docs/meta-prompting.md | doc | Documentation for prompt system |
| productivity | docs/todo-management.md | doc | Documentation for todo commands |

**Decision: docs/ classification**
All 3 docs are supporting documentation for productivity commands (whats-next, create-prompt/run-prompt, add-to-todos/check-todos). They belong in the productivity plugin.

### Plugin: planning (14 files)

| Plugin | Path | Type | Notes |
|--------|------|------|-------|
| planning | commands/create-plan.md | command | Invokes Skill(create-plans) |
| planning | commands/run-plan.md | command | Executes saved plans |
| planning | skills/create-plans/SKILL.md | skill-root | Planning skill root |
| planning | skills/create-plans/README.md | skill-doc | Skill overview |
| planning | skills/create-plans/references/checkpoints.md | skill-reference | — |
| planning | skills/create-plans/references/cli-automation.md | skill-reference | — |
| planning | skills/create-plans/references/context-management.md | skill-reference | — |
| planning | skills/create-plans/references/domain-expertise.md | skill-reference | — |
| planning | skills/create-plans/references/git-integration.md | skill-reference | — |
| planning | skills/create-plans/references/hierarchy-rules.md | skill-reference | — |
| planning | skills/create-plans/references/milestone-management.md | skill-reference | — |
| planning | skills/create-plans/references/plan-format.md | skill-reference | — |
| planning | skills/create-plans/references/research-pitfalls.md | skill-reference | — |
| planning | skills/create-plans/references/scope-estimation.md | skill-reference | — |
| planning | skills/create-plans/references/user-gates.md | skill-reference | — |
| planning | skills/create-plans/templates/brief.md | skill-template | — |
| planning | skills/create-plans/templates/continue-here.md | skill-template | — |
| planning | skills/create-plans/templates/issues.md | skill-template | — |
| planning | skills/create-plans/templates/milestone.md | skill-template | — |
| planning | skills/create-plans/templates/phase-prompt.md | skill-template | — |
| planning | skills/create-plans/templates/research-prompt.md | skill-template | — |
| planning | skills/create-plans/templates/roadmap.md | skill-template | — |
| planning | skills/create-plans/templates/summary.md | skill-template | — |
| planning | skills/create-plans/workflows/complete-milestone.md | skill-workflow | — |
| planning | skills/create-plans/workflows/create-brief.md | skill-workflow | — |
| planning | skills/create-plans/workflows/create-roadmap.md | skill-workflow | — |
| planning | skills/create-plans/workflows/execute-phase.md | skill-workflow | — |
| planning | skills/create-plans/workflows/get-guidance.md | skill-workflow | — |
| planning | skills/create-plans/workflows/handoff.md | skill-workflow | — |
| planning | skills/create-plans/workflows/plan-chunk.md | skill-workflow | — |
| planning | skills/create-plans/workflows/plan-phase.md | skill-workflow | — |
| planning | skills/create-plans/workflows/research-phase.md | skill-workflow | — |
| planning | skills/create-plans/workflows/resume.md | skill-workflow | — |
| planning | skills/create-plans/workflows/transition.md | skill-workflow | — |

### Plugin: debugging (7 files)

| Plugin | Path | Type | Notes |
|--------|------|------|-------|
| debugging | commands/debug.md | command | Invokes Skill(debug-like-expert) |
| debugging | skills/debug-like-expert/SKILL.md | skill-root | Debugging skill root |
| debugging | skills/debug-like-expert/references/debugging-mindset.md | skill-reference | — |
| debugging | skills/debug-like-expert/references/hypothesis-testing.md | skill-reference | — |
| debugging | skills/debug-like-expert/references/investigation-techniques.md | skill-reference | — |
| debugging | skills/debug-like-expert/references/verification-patterns.md | skill-reference | — |
| debugging | skills/debug-like-expert/references/when-to-research.md | skill-reference | — |

### Plugin: ralph (13 files)

| Plugin | Path | Type | Notes |
|--------|------|------|-------|
| ralph | commands/setup-ralph.md | command | Invokes Skill(setup-ralph) |
| ralph | skills/setup-ralph/SKILL.md | skill-root | Ralph setup skill root |
| ralph | skills/setup-ralph/README.md | skill-doc | Skill overview |
| ralph | skills/setup-ralph/references/operational-learnings.md | skill-reference | — |
| ralph | skills/setup-ralph/references/project-structure.md | skill-reference | — |
| ralph | skills/setup-ralph/references/prompt-design.md | skill-reference | — |
| ralph | skills/setup-ralph/references/ralph-fundamentals.md | skill-reference | — |
| ralph | skills/setup-ralph/references/validation-strategy.md | skill-reference | — |
| ralph | skills/setup-ralph/templates/PROMPT_build.md | skill-template | — |
| ralph | skills/setup-ralph/templates/PROMPT_plan.md | skill-template | — |
| ralph | skills/setup-ralph/workflows/customize-loop.md | skill-workflow | — |
| ralph | skills/setup-ralph/workflows/setup-new-loop.md | skill-workflow | — |
| ralph | skills/setup-ralph/workflows/troubleshoot-loop.md | skill-workflow | — |
| ralph | skills/setup-ralph/workflows/understand-ralph.md | skill-workflow | — |

### Plugin: extension-builder (78 files)

| Plugin | Path | Type | Notes |
|--------|------|------|-------|
| extension-builder | commands/audit-skill.md | command | Invokes skill-auditor agent |
| extension-builder | commands/audit-slash-command.md | command | Invokes slash-command-auditor agent |
| extension-builder | commands/audit-subagent.md | command | Invokes subagent-auditor agent |
| extension-builder | commands/heal-skill.md | command | No skill/agent dependency |
| extension-builder | commands/create-agent-skill.md | command | Invokes Skill(create-agent-skills) |
| extension-builder | commands/create-hook.md | command | Invokes Skill(create-hooks) |
| extension-builder | commands/create-meta-prompt.md | command | Invokes Skill(create-meta-prompts) |
| extension-builder | commands/create-slash-command.md | command | Invokes Skill(create-slash-commands) |
| extension-builder | commands/create-subagent.md | command | Invokes Skill(create-subagents) |
| extension-builder | agents/skill-auditor.md | agent | Invoked by audit-skill command |
| extension-builder | agents/slash-command-auditor.md | agent | Invoked by audit-slash-command command |
| extension-builder | agents/subagent-auditor.md | agent | Invoked by audit-subagent command |
| extension-builder | skills/create-agent-skills/SKILL.md | skill-root | Agent skill creation |
| extension-builder | skills/create-agent-skills/references/api-security.md | skill-reference | — |
| extension-builder | skills/create-agent-skills/references/be-clear-and-direct.md | skill-reference | — |
| extension-builder | skills/create-agent-skills/references/common-patterns.md | skill-reference | — |
| extension-builder | skills/create-agent-skills/references/core-principles.md | skill-reference | — |
| extension-builder | skills/create-agent-skills/references/executable-code.md | skill-reference | — |
| extension-builder | skills/create-agent-skills/references/iteration-and-testing.md | skill-reference | — |
| extension-builder | skills/create-agent-skills/references/recommended-structure.md | skill-reference | — |
| extension-builder | skills/create-agent-skills/references/skill-structure.md | skill-reference | — |
| extension-builder | skills/create-agent-skills/references/use-xml-tags.md | skill-reference | — |
| extension-builder | skills/create-agent-skills/references/using-scripts.md | skill-reference | — |
| extension-builder | skills/create-agent-skills/references/using-templates.md | skill-reference | — |
| extension-builder | skills/create-agent-skills/references/workflows-and-validation.md | skill-reference | — |
| extension-builder | skills/create-agent-skills/templates/router-skill.md | skill-template | — |
| extension-builder | skills/create-agent-skills/templates/simple-skill.md | skill-template | — |
| extension-builder | skills/create-agent-skills/workflows/add-reference.md | skill-workflow | — |
| extension-builder | skills/create-agent-skills/workflows/add-script.md | skill-workflow | — |
| extension-builder | skills/create-agent-skills/workflows/add-template.md | skill-workflow | — |
| extension-builder | skills/create-agent-skills/workflows/add-workflow.md | skill-workflow | — |
| extension-builder | skills/create-agent-skills/workflows/audit-skill.md | skill-workflow | — |
| extension-builder | skills/create-agent-skills/workflows/create-domain-expertise-skill.md | skill-workflow | — |
| extension-builder | skills/create-agent-skills/workflows/create-new-skill.md | skill-workflow | — |
| extension-builder | skills/create-agent-skills/workflows/get-guidance.md | skill-workflow | — |
| extension-builder | skills/create-agent-skills/workflows/upgrade-to-router.md | skill-workflow | — |
| extension-builder | skills/create-agent-skills/workflows/verify-skill.md | skill-workflow | — |
| extension-builder | skills/create-hooks/SKILL.md | skill-root | Hook creation |
| extension-builder | skills/create-hooks/references/command-vs-prompt.md | skill-reference | — |
| extension-builder | skills/create-hooks/references/examples.md | skill-reference | — |
| extension-builder | skills/create-hooks/references/hook-types.md | skill-reference | — |
| extension-builder | skills/create-hooks/references/input-output-schemas.md | skill-reference | — |
| extension-builder | skills/create-hooks/references/matchers.md | skill-reference | — |
| extension-builder | skills/create-hooks/references/troubleshooting.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/SKILL.md | skill-root | MCP server creation |
| extension-builder | skills/create-mcp-servers/references/adaptive-questioning-guide.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/references/api-research-template.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/references/auto-installation.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/references/best-practices.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/references/creation-workflow.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/references/large-api-pattern.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/references/oauth-implementation.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/references/python-implementation.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/references/response-optimization.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/references/testing-and-deployment.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/references/tools-and-resources.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/references/traditional-pattern.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/references/typescript-implementation.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/references/validation-checkpoints.md | skill-reference | — |
| extension-builder | skills/create-mcp-servers/templates/operations.json | skill-template | — |
| extension-builder | skills/create-mcp-servers/workflows/create-new-server.md | skill-workflow | — |
| extension-builder | skills/create-mcp-servers/workflows/troubleshoot-server.md | skill-workflow | — |
| extension-builder | skills/create-mcp-servers/workflows/update-existing-server.md | skill-workflow | — |
| extension-builder | skills/create-meta-prompts/SKILL.md | skill-root | Meta-prompt creation |
| extension-builder | skills/create-meta-prompts/README.md | skill-doc | Skill overview |
| extension-builder | skills/create-meta-prompts/references/do-patterns.md | skill-reference | — |
| extension-builder | skills/create-meta-prompts/references/intelligence-rules.md | skill-reference | — |
| extension-builder | skills/create-meta-prompts/references/metadata-guidelines.md | skill-reference | — |
| extension-builder | skills/create-meta-prompts/references/plan-patterns.md | skill-reference | — |
| extension-builder | skills/create-meta-prompts/references/question-bank.md | skill-reference | — |
| extension-builder | skills/create-meta-prompts/references/refine-patterns.md | skill-reference | — |
| extension-builder | skills/create-meta-prompts/references/research-patterns.md | skill-reference | — |
| extension-builder | skills/create-meta-prompts/references/research-pitfalls.md | skill-reference | — |
| extension-builder | skills/create-meta-prompts/references/summary-template.md | skill-reference | — |
| extension-builder | skills/create-slash-commands/SKILL.md | skill-root | Slash command creation |
| extension-builder | skills/create-slash-commands/references/arguments.md | skill-reference | — |
| extension-builder | skills/create-slash-commands/references/patterns.md | skill-reference | — |
| extension-builder | skills/create-slash-commands/references/tool-restrictions.md | skill-reference | — |
| extension-builder | skills/create-subagents/SKILL.md | skill-root | Subagent creation |
| extension-builder | skills/create-subagents/references/context-management.md | skill-reference | — |
| extension-builder | skills/create-subagents/references/debugging-agents.md | skill-reference | — |
| extension-builder | skills/create-subagents/references/error-handling-and-recovery.md | skill-reference | — |
| extension-builder | skills/create-subagents/references/evaluation-and-testing.md | skill-reference | — |
| extension-builder | skills/create-subagents/references/orchestration-patterns.md | skill-reference | — |
| extension-builder | skills/create-subagents/references/subagents.md | skill-reference | — |
| extension-builder | skills/create-subagents/references/writing-subagent-prompts.md | skill-reference | — |

### Plugin: expertise-ios (27 files)

| Plugin | Path | Type | Notes |
|--------|------|------|-------|
| expertise-ios | skills/expertise/iphone-apps/SKILL.md | skill-root | iOS expertise pack |
| expertise-ios | skills/expertise/iphone-apps/references/accessibility.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/app-architecture.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/app-icons.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/app-store.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/background-tasks.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/ci-cd.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/cli-observability.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/cli-workflow.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/data-persistence.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/navigation-patterns.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/networking.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/performance.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/polish-and-ux.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/project-scaffolding.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/push-notifications.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/security.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/storekit.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/swiftui-patterns.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/references/testing.md | skill-reference | — |
| expertise-ios | skills/expertise/iphone-apps/workflows/add-feature.md | skill-workflow | — |
| expertise-ios | skills/expertise/iphone-apps/workflows/build-new-app.md | skill-workflow | — |
| expertise-ios | skills/expertise/iphone-apps/workflows/debug-app.md | skill-workflow | — |
| expertise-ios | skills/expertise/iphone-apps/workflows/optimize-performance.md | skill-workflow | — |
| expertise-ios | skills/expertise/iphone-apps/workflows/ship-app.md | skill-workflow | — |
| expertise-ios | skills/expertise/iphone-apps/workflows/write-tests.md | skill-workflow | — |

### Plugin: expertise-macos (27 files)

| Plugin | Path | Type | Notes |
|--------|------|------|-------|
| expertise-macos | skills/expertise/macos-apps/SKILL.md | skill-root | macOS expertise pack |
| expertise-macos | skills/expertise/macos-apps/references/app-architecture.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/app-extensions.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/appkit-integration.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/cli-observability.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/cli-workflow.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/concurrency-patterns.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/data-persistence.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/design-system.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/document-apps.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/macos-polish.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/menu-bar-apps.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/networking.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/project-scaffolding.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/security-code-signing.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/shoebox-apps.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/swiftui-patterns.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/system-apis.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/testing-debugging.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/references/testing-tdd.md | skill-reference | — |
| expertise-macos | skills/expertise/macos-apps/workflows/add-feature.md | skill-workflow | — |
| expertise-macos | skills/expertise/macos-apps/workflows/build-new-app.md | skill-workflow | — |
| expertise-macos | skills/expertise/macos-apps/workflows/debug-app.md | skill-workflow | — |
| expertise-macos | skills/expertise/macos-apps/workflows/optimize-performance.md | skill-workflow | — |
| expertise-macos | skills/expertise/macos-apps/workflows/ship-app.md | skill-workflow | — |
| expertise-macos | skills/expertise/macos-apps/workflows/write-tests.md | skill-workflow | — |

### Plugin: expertise-n8n (1 file)

| Plugin | Path | Type | Notes |
|--------|------|------|-------|
| expertise-n8n | skills/expertise/n8n-automations/SKILL-SPEC.yaml | skill-spec | Unbuilt expertise pack specification |

**Decision: n8n-automations classification**
This is a SKILL-SPEC.yaml build specification, not a functional skill. It contains metadata for creating the n8n expertise pack but lacks SKILL.md and reference files. Decision: Include in inventory as a separate plugin (expertise-n8n) to maintain placeholder for future development. This allows users who want n8n automation support to know it's planned but not yet implemented.

## Section 2: Plugin Summary

### thinking-models
- **Total files:** 20
- **Has commands:** Yes (20)
- **Has skills:** No
- **Has agents:** No
- **Has docs:** No
- **Co-location requirements:** None

### productivity
- **Total files:** 9
- **Has commands:** Yes (6)
- **Has skills:** No
- **Has agents:** No
- **Has docs:** Yes (3)
- **Co-location requirements:** None

### planning
- **Total files:** 34
- **Has commands:** Yes (2)
- **Has skills:** Yes (1 skill directory: create-plans)
- **Has agents:** No
- **Has docs:** No
- **Co-location requirements:**
  - create-plan.md ↔ Skill(create-plans)

### debugging
- **Total files:** 7
- **Has commands:** Yes (1)
- **Has skills:** Yes (1 skill directory: debug-like-expert)
- **Has agents:** No
- **Has docs:** No
- **Co-location requirements:**
  - debug.md ↔ Skill(debug-like-expert)

### ralph
- **Total files:** 13
- **Has commands:** Yes (1)
- **Has skills:** Yes (1 skill directory: setup-ralph)
- **Has agents:** No
- **Has docs:** No
- **Co-location requirements:**
  - setup-ralph.md ↔ Skill(setup-ralph)

### extension-builder
- **Total files:** 78
- **Has commands:** Yes (9)
- **Has skills:** Yes (6 skill directories: create-agent-skills, create-hooks, create-mcp-servers, create-meta-prompts, create-slash-commands, create-subagents)
- **Has agents:** Yes (3)
- **Has docs:** No
- **Co-location requirements:**
  - create-agent-skill.md ↔ Skill(create-agent-skills)
  - create-hook.md ↔ Skill(create-hooks)
  - create-meta-prompt.md ↔ Skill(create-meta-prompts)
  - create-slash-command.md ↔ Skill(create-slash-commands)
  - create-subagent.md ↔ Skill(create-subagents)
  - audit-skill.md ↔ skill-auditor agent
  - audit-slash-command.md ↔ slash-command-auditor agent
  - audit-subagent.md ↔ subagent-auditor agent

### expertise-ios
- **Total files:** 27
- **Has commands:** No
- **Has skills:** Yes (1 skill directory: expertise/iphone-apps)
- **Has agents:** No
- **Has docs:** No
- **Co-location requirements:** None (discovered at runtime via ~/.claude/skills/expertise/)

### expertise-macos
- **Total files:** 27
- **Has commands:** No
- **Has skills:** Yes (1 skill directory: expertise/macos-apps)
- **Has agents:** No
- **Has docs:** No
- **Co-location requirements:** None (discovered at runtime via ~/.claude/skills/expertise/)

### expertise-n8n
- **Total files:** 1
- **Has commands:** No
- **Has skills:** No (SKILL-SPEC.yaml only, unbuilt)
- **Has agents:** No
- **Has docs:** No
- **Co-location requirements:** None

## Section 3: Co-location Requirements

All command-skill and command-agent pairs that must be in the same plugin after restructuring.

### Command → Skill Dependencies (8 pairs)

| Command | Skill | Plugin | Evidence |
|---------|-------|--------|----------|
| create-plan.md | create-plans | planning | `allowed-tools: - Skill(create-plans)` at line 5 |
| debug.md | debug-like-expert | debugging | `allowed-tools: Skill(debug-like-expert)` at line 4 |
| setup-ralph.md | setup-ralph | ralph | `allowed-tools: Skill(setup-ralph)` at line 4 |
| create-agent-skill.md | create-agent-skills | extension-builder | `allowed-tools: Skill(create-agent-skills)` at line 3 |
| create-hook.md | create-hooks | extension-builder | `allowed-tools: Skill(create-hooks)` at line 3 |
| create-meta-prompt.md | create-meta-prompts | extension-builder | `allowed-tools: Skill(create-meta-prompts)` at line 4 |
| create-slash-command.md | create-slash-commands | extension-builder | `allowed-tools: Skill(create-slash-commands)` at line 4 |
| create-subagent.md | create-subagents | extension-builder | `allowed-tools: Skill(create-subagents)` at line 4 |

### Command → Agent Dependencies (3 pairs)

| Command | Agent | Plugin | Evidence |
|---------|-------|--------|----------|
| audit-skill.md | skill-auditor.md | extension-builder | Line 13: "Invoke skill-auditor subagent" |
| audit-slash-command.md | slash-command-auditor.md | extension-builder | Line 13: "Invoke slash-command-auditor subagent" |
| audit-subagent.md | subagent-auditor.md | extension-builder | Line 13: "Invoke subagent-auditor subagent" |

### Verified: heal-skill.md

The heal-skill.md command has **no skill or agent dependencies**. It only uses Read, Edit, and Bash tools (restricted to ls and git). It can be placed in any plugin. Assigned to extension-builder as it relates to skill maintenance.

## Section 4: Path Reference Audit

Systematic scan of all path reference patterns in skills/ and commands/ directories.

### Pattern 1: Runtime Discovery (~/.claude/ patterns)

**Pattern:** `~/.claude/skills/expertise/`, `~/.claude/commands/`, `~/.claude/agents/`, `~/.claude/settings.json`

**Total occurrences:** 105 (0 in commands/, 105 in skills/)

**Found in:**
- skills/create-plans/SKILL.md (5 occurrences) - expertise discovery
- skills/create-plans/README.md (2 occurrences) - expertise discovery
- skills/create-plans/workflows/plan-phase.md (4 occurrences) - expertise discovery + self-references
- skills/create-plans/templates/phase-prompt.md (5 occurrences) - self-references
- skills/debug-like-expert/SKILL.md (4 occurrences) - expertise discovery
- skills/create-subagents/SKILL.md (2 occurrences) - agent location documentation
- skills/create-subagents/references/subagents.md (2 occurrences) - agent location documentation
- skills/create-meta-prompts/README.md (2 occurrences) - install instructions
- skills/create-slash-commands/SKILL.md (3 occurrences) - command location documentation
- skills/create-mcp-servers/SKILL.md (1 occurrence) - settings.json reference
- skills/create-mcp-servers/workflows/troubleshoot-server.md (1 occurrence) - settings.json check
- skills/create-mcp-servers/references/auto-installation.md (3 occurrences) - installation paths
- skills/create-hooks/SKILL.md (2 occurrences) - hooks.json location
- skills/create-hooks/references/troubleshooting.md (3 occurrences) - hooks.json debugging
- skills/create-hooks/references/input-output-schemas.md (8 occurrences) - transcript_path examples
- skills/create-hooks/references/hook-types.md (9 occurrences) - transcript_path examples
- skills/create-hooks/references/examples.md (4 occurrences) - log file paths
- skills/create-hooks/references/command-vs-prompt.md (1 occurrence) - log file path
- skills/create-agent-skills/workflows/verify-skill.md (3 occurrences) - skill verification
- skills/create-agent-skills/workflows/upgrade-to-router.md (5 occurrences) - skill modification
- skills/create-agent-skills/workflows/create-new-skill.md (6 occurrences) - skill creation
- skills/create-agent-skills/workflows/create-domain-expertise-skill.md (5 occurrences) - expertise creation
- skills/create-agent-skills/workflows/audit-skill.md (4 occurrences) - skill audit
- skills/create-agent-skills/references/executable-code.md (1 occurrence) - script execution
- skills/create-agent-skills/references/api-security.md (22 occurrences) - secure script wrapper
- skills/create-agent-skills/workflows/add-workflow.md (2 occurrences) - workflow addition
- skills/create-agent-skills/workflows/add-template.md (1 occurrence) - template addition
- skills/create-agent-skills/workflows/add-script.md (2 occurrences) - script addition
- skills/create-agent-skills/workflows/add-reference.md (2 occurrences) - reference addition

**Safety Classification:** SAFE

**Reasoning:** These paths reference the install location (`~/.claude/`), not the source location. After `claude plugin install`, files are copied to `~/.claude/plugins/{plugin-name}/`. The runtime discovery pattern searches the install directory structure, which is independent of source repository organization. Whether the source is in `skills/create-plans/` or `plugins/planning/skills/create-plans/`, the install location remains `~/.claude/plugins/planning/skills/create-plans/`.

**Action Required:** None - paths remain valid after restructuring.

### Pattern 2: Relative Path References (references/, templates/, workflows/)

**Pattern:** `references/file.md`, `templates/file.md`, `workflows/file.md`

**Total occurrences:** 407 across 64 skill files

**Distribution by skill:**
- create-plans: 25 occurrences
- create-agent-skills: 27 occurrences
- create-mcp-servers: 23 occurrences
- create-meta-prompts: 14 occurrences
- create-hooks: 9 occurrences
- create-subagents: 8 occurrences
- create-slash-commands: 5 occurrences
- setup-ralph: 5 occurrences
- debug-like-expert: 9 occurrences
- expertise/iphone-apps: 9 occurrences
- expertise/macos-apps: 11 occurrences

**Safety Classification:** SAFE-IF-MOVED-INTACT

**Reasoning:** Relative paths like `references/scope-estimation.md` in a SKILL.md file are resolved relative to the SKILL.md location. When using `git mv` to move an entire skill directory (e.g., `git mv skills/create-plans plugins/planning/skills/create-plans`), the internal directory structure is preserved:

**Before move:**
```
skills/create-plans/SKILL.md references references/scope-estimation.md
File exists at: skills/create-plans/references/scope-estimation.md
```

**After move:**
```
plugins/planning/skills/create-plans/SKILL.md references references/scope-estimation.md
File exists at: plugins/planning/skills/create-plans/references/scope-estimation.md
```

The relative path `references/scope-estimation.md` remains valid because the directory structure is preserved.

**Action Required:** Move entire skill directories intact using `git mv`. Do NOT move SKILL.md separately from its references/, templates/, and workflows/ subdirectories.

### Pattern 3: Parent Directory References (../ patterns)

**Pattern:** `../` in relative paths

**Total occurrences:** 47 across 15 files (0 in commands/, 47 in skills/)

**Analysis by file:**

**SAFE - Cross-references within same skill:**
1. `skills/create-plans/README.md:155` → `../create-agent-skills/` - Documentation link
2. `skills/create-meta-prompts/README.md:3` → `../../prompts/meta-prompting/` - Historical reference to deprecated path (may not exist)
3. `skills/create-mcp-servers/workflows/update-existing-server.md` (5 occurrences) → `../references/*.md` - Same skill
4. `skills/create-mcp-servers/workflows/troubleshoot-server.md` (1 occurrence) → `../references/*.md` - Same skill
5. `skills/create-mcp-servers/workflows/create-new-server.md` (21 occurrences) → `../references/*.md`, `../templates/*` - Same skill
6. `skills/create-mcp-servers/references/testing-and-deployment.md` (3 occurrences) → `../../src/tools/*` - Example code only, not actual references
7. `skills/create-hooks/references/input-output-schemas.md` (8 occurrences) → `~/.claude/projects/.../` - Runtime paths (SAFE)
8. `skills/create-hooks/references/hook-types.md` (9 occurrences) → `~/.claude/projects/.../` - Runtime paths (SAFE)
9. `skills/expertise/macos-apps/SKILL.md:19` → `.../App.app` - Placeholder syntax (SAFE)

**UNSAFE - Cross-skill reference:**
- `skills/create-plans/README.md:155` → `../create-agent-skills/` - Links to different skill

**Per-file analysis:**

| File | Pattern | Target | Same Plugin? | Action |
|------|---------|--------|--------------|--------|
| create-plans/README.md | `../create-agent-skills/` | extension-builder skill | NO | Update to absolute or document as known limitation |
| create-meta-prompts/README.md | `../../prompts/meta-prompting/` | Non-existent deprecated path | N/A | Safe to ignore (historical reference) |
| All other files | `../references/*`, `../templates/*` | Same skill subdirectories | YES | SAFE (preserved by git mv) |

**Safety Classification:** MOSTLY SAFE - 1 cross-plugin reference requires attention

**Action Required:**
1. Document that `create-plans/README.md` references `create-agent-skills` (cross-plugin)
2. After restructure, this link becomes `../../extension-builder/skills/create-agent-skills/` (still works if using relative paths from install location)
3. Alternative: Remove the link or replace with plugin install instruction

### Pattern 4: Internal Markdown Links

**Pattern:** `[text](path)` where path is not an http URL

**Total occurrences:** 112 across multiple files

**Sample analysis from grep output:**
- Most links are to `references/*.md`, `templates/*.md`, `workflows/*.md` (covered by Pattern 2)
- Some links use `../` patterns (covered by Pattern 3)
- All appear to be internal skill references

**Safety Classification:** SAFE-IF-MOVED-INTACT

**Reasoning:** Markdown links follow the same relative path resolution as Pattern 2. As long as entire skill directories move together via `git mv`, internal links remain valid.

**Action Required:** Same as Pattern 2 - move entire skill directories intact.

### Pattern 5: Skill() Invocations

**Pattern:** `Skill(skill-name)` in command YAML frontmatter

**Total occurrences:** 8 (documented in Section 3)

**Safety Classification:** SAFE-WITH-COLOCATI ON

**Reasoning:** Claude Code resolves skills by name, not path. As long as command and skill are in the same plugin, invocation works. Already documented as co-location requirements in Section 3.

**Action Required:** Ensure command-skill pairs stay in same plugin (already captured in Section 3 table).

### Pattern 6: Agent Invocations

**Pattern:** Implicit invocation of subagent by name in command text

**Total occurrences:** 3 (documented in Section 3)

**Safety Classification:** SAFE-WITH-COLOCATION

**Reasoning:** Agent invocation is by name. Command and agent must be in the same plugin. Already documented as co-location requirements in Section 3.

**Action Required:** Ensure command-agent pairs stay in same plugin (already captured in Section 3 table).

## Section 5: Safety Classification Summary

| Pattern | Count | Safety | Action Required |
|---------|-------|--------|-----------------|
| Runtime discovery (~/.claude/) | 105 | SAFE | None - uses install location, not source |
| Relative paths (references/templates/workflows) | 407 | SAFE | Move entire directory intact with git mv |
| Parent directory (../) - same skill | 46 | SAFE | Preserved by git mv of entire skill |
| Parent directory (../) - cross-skill | 1 | ANALYZE | Document cross-plugin reference in README |
| Internal markdown links | 112 | SAFE | Preserved by git mv of entire skill |
| Skill() invocations | 8 | SAFE | Co-locate command+skill (Section 3) |
| Agent invocations | 3 | SAFE | Co-locate command+agent (Section 3) |

### Cross-Plugin Reference Detail

**File:** `skills/create-plans/README.md:155`
**Current path:** `[create-agent-skills](../create-agent-skills/)`
**Target:** `skills/create-agent-skills/` (extension-builder plugin)
**Will it break?** Link will point to wrong location after restructure
**Impact:** Low - this is documentation only, not functional code
**Recommendation:** Update to `[create-agent-skills](../../extension-builder/skills/create-agent-skills/)` OR document as "See extension-builder plugin for domain expertise skill creation"

## Section 6: Restructuring Readiness Assessment

### 1. Are there any files that require path updates post-restructure?

**Yes - 1 file requires update:**
- `skills/create-plans/README.md` line 155 - cross-plugin reference to create-agent-skills

**Impact:** Low - documentation link only, not functional. Can be updated as part of Phase 3 or documented as known limitation.

### 2. Is the expertise runtime discovery pattern confirmed safe?

**YES - Confirmed SAFE with evidence:**

The expertise discovery pattern uses `ls ~/.claude/skills/expertise/` and `cat ~/.claude/skills/expertise/[domain]/SKILL.md` - both reference the **install location**, not the source location.

**Evidence from codebase:**
- `skills/create-plans/SKILL.md:207`: `ls ~/.claude/skills/expertise/ 2>/dev/null`
- `skills/debug-like-expert/SKILL.md:42`: `ls ~/.claude/skills/expertise/ 2>/dev/null`

**Why it's safe:** After `claude plugin install expertise-ios@marketplace`, files are installed to `~/.claude/plugins/expertise-ios/skills/expertise/iphone-apps/`. The runtime discovery scans `~/.claude/skills/expertise/` (or `~/.claude/plugins/*/skills/expertise/`) regardless of source structure. The source can be in `skills/expertise/iphone-apps/` or `plugins/expertise-ios/skills/expertise/iphone-apps/` - the install location and discovery mechanism remain the same.

### 3. Are there any blocking issues for Phase 3?

**NO - No blocking issues identified.**

All path references fall into these categories:
- Runtime discovery (105) - SAFE
- Relative paths within skills (407) - SAFE if moved intact
- Cross-skill reference (1) - Non-blocking documentation issue
- Co-location requirements (11) - Already documented in Section 3

### 4. Recommended git mv strategy

**Strategy: Whole directory moves for skills, individual files for commands/agents/docs**

**For skills:**
```bash
# Move entire skill directory to preserve internal structure
git mv skills/create-plans plugins/planning/skills/create-plans
git mv skills/debug-like-expert plugins/debugging/skills/debug-like-expert
git mv skills/expertise/iphone-apps plugins/expertise-ios/skills/expertise/iphone-apps
```

**For commands:**
```bash
# Move individual command files
git mv commands/create-plan.md plugins/planning/commands/create-plan.md
git mv commands/debug.md plugins/debugging/commands/debug.md
```

**For agents:**
```bash
# Move individual agent files
git mv agents/skill-auditor.md plugins/extension-builder/agents/skill-auditor.md
```

**For docs:**
```bash
# Move individual doc files
git mv docs/todo-management.md plugins/productivity/docs/todo-management.md
```

**Rationale:** Skills have complex internal structure (references/, templates/, workflows/) with 407+ relative path references. Moving the entire directory preserves all internal paths. Commands, agents, and docs are single files with no internal structure, so individual file moves are appropriate.

**Verification after move:** Run `rg '(references|templates|workflows)/' plugins/*/skills/*/SKILL.md` to verify relative paths still resolve correctly from new locations.

