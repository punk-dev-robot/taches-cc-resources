# Project Research Summary

**Project:** Claude Code Multi-Plugin Architecture (taches-cc-resources modularization)
**Domain:** Developer tools ecosystem restructuring
**Researched:** 2026-02-09
**Confidence:** MEDIUM

## Executive Summary

This project involves brownfield restructuring of the taches-cc-resources plugin from a monolithic architecture into 9 independent, modular plugins within a single repository. Research confirms that Claude Code's plugin system (v2.1.37) structurally supports multi-plugin repositories through marketplace.json manifests with distinct source paths per plugin, but this pattern lacks official documentation and requires empirical validation. The restructuring is primarily organizational work (directory moves, config files) with no code changes required since plugins are convention-based markdown files. The critical path involves validating marketplace.json multi-plugin behavior early, ensuring path references remain intact, and testing selective installation scenarios since the entire value proposition depends on users being able to install individual plugins independently.

The recommended approach uses a flat multi-plugin structure with a `plugins/` subdirectory containing 9 self-contained plugins, plus a meta-plugin that maintains backwards compatibility by installing all modules. The architecture preserves Claude Code's install semantics where subdirectory structures within `commands/`, `skills/`, and `agents/` are copied to `~/.claude/` exactly as they appear in source. The main risk is silently broken installations due to marketplace.json misconfiguration, which requires careful testing with local installs before proposing upstream. Secondary risks include documentation drift (users not understanding modular structure) and testing only the happy path (missing edge cases in selective installation).

## Key Findings

### Recommended Stack

**No build tooling required.** This is a pure restructuring project where all artifacts are markdown and JSON files consumed directly by Claude Code's plugin system without transpilation or bundling.

**Core technologies:**
- **Git mv**: Preserves file history during restructuring — essential for maintaining attribution across repository transformation
- **Claude CLI validation tools**: `claude plugin validate` confirms marketplace.json and plugin.json schema compliance before testing
- **Conventional directory structure**: Commands/, skills/, agents/ directories are discovery conventions that Claude Code's installer copies verbatim to `~/.claude/`

**Critical finding:** Claude Code's plugin system is convention-based, not build-based. Each plugin needs only a `.claude-plugin/plugin.json` manifest and the appropriate directory structure. The marketplace.json validates with multiple plugin entries (tested with current repo), but actual multi-plugin installation behavior is untested in production.

### Expected Features

Research identified 7 table stakes features, 8 differentiating features, and 10 deliberate anti-features for this modular plugin architecture.

**Must have (table stakes):**
- Independent installation — Each plugin installs/uninstalls without affecting others
- All-in-one backwards compatibility — Meta-plugin installs all 9 modules with single command
- Graceful handling of missing optional dependencies — Planning/debugging work without expertise packs
- No internal path breakage — All relative references within skills remain valid after restructuring
- Single source of truth — Each file exists in exactly one plugin, no duplication
- Semantic versioning per plugin — Independent version numbers enable independent releases
- Clear plugin naming convention — Consistent taches:domain-name format for discoverability

**Should have (competitive):**
- Plugin dependency declaration — Explicit "enhanced by" relationships documented in plugin.json
- Plugin discovery via tags — Rich metadata enables filtering (productivity, meta-programming, debugging)
- Migration guide for existing users — Documentation showing monolithic → modular transition path
- Recommended plugin bundles — Pre-defined combinations for common workflows (iOS dev, macOS dev)

**Defer (v2+):**
- Plugin isolation testing — Automated CI that validates each plugin works independently (HIGH value but HIGH effort)
- Cross-plugin usage analytics — Understanding install patterns requires marketplace infrastructure
- Per-plugin changelogs — Focused changelogs per module improve UX but add maintenance burden

**Deliberate anti-features:**
- Hard dependencies between plugins — Would defeat modular architecture purpose
- Dependency resolution/package manager — Scope creep, graceful degradation handles this
- Plugin versioning constraints — "Requires version X.Y" adds complexity without value
- Custom plugin loader — Work within Claude Code's existing plugin system

### Architecture Approach

The target architecture uses Pattern 1 (Flat Multi-Plugin) with a `plugins/` subdirectory containing 9 independent plugins and a root meta-plugin that aggregates them. Each plugin has its own `.claude-plugin/plugin.json` manifest and isolated `commands/`, `skills/`, or `agents/` directories. The marketplace.json at root lists all 10 plugins (9 modules + meta) with source paths pointing to their respective subdirectories.

**Major components:**
1. **Independent functional plugins** — thinking-models (12 commands), research (8 commands), extension-builder (9 commands + 6 skills + 3 agents), planning (2 commands + 1 skill), productivity (5 commands), debugging (1 command + 1 skill), ralph (1 command + 1 skill)
2. **Domain expertise plugins** — expertise-macos, expertise-ios, expertise-n8n (each contains skills/expertise/[domain]/ structure)
3. **Meta-plugin aggregator** — taches-cc-resources at root with marketplace.json listing all 9 as dependencies, maintains backwards compatibility

**Critical architectural insight:** Install path preservation is automatic because Claude Code copies subdirectory structures verbatim. A file at `plugins/thinking-models/commands/consider/pareto.md` installs to `~/.claude/commands/consider/pareto.md` — the nested structure is preserved. This means internal relative references (`../references/file.md`) continue working post-install without modification.

**Path reference patterns analyzed:**
- Within-skill relative paths: SAFE (structure preserved within skill directory)
- Cross-skill absolute paths to `~/.claude/skills/other-skill/`: SAFE (references installed location)
- Runtime skill discovery: SAFE (scans `~/.claude/skills/expertise/` at runtime, works regardless of which plugins installed)
- Template-embedded paths: SAFE (templates use installed paths like `~/.claude/skills/create-plans/`)

Only 4 documentation files require path updates: root README.md and 3 skill READMEs with cross-references.

### Critical Pitfalls

Based on analysis of similar plugin ecosystem restructuring projects, these are the highest-risk failure modes:

1. **marketplace.json source path misconfiguration** — Silent installation failures if source paths don't resolve correctly from repo root; requires testing with both local file:// installs and GitHub installs; validation: each source path must point to directory containing `.claude-plugin/plugin.json`

2. **Meta-plugin dependency order and installation failures** — If meta-plugin references sub-plugins with incorrect paths or circular dependencies, the all-in-one install breaks; prevention: meta-plugin should be pure aggregator with no content, source paths relative to marketplace.json location

3. **Domain expertise graceful skip not actually graceful** — create-plans and debug-like-expert scan for `~/.claude/skills/expertise/` but might fail ungracefully if directory doesn't exist; requires explicit testing of "install planning WITHOUT expertise" scenario

4. **Testing only the happy path** — Installing meta-plugin and verifying all commands work doesn't validate the modular value proposition; must test individual plugin installs, various combinations, installation orders, and uninstall cycles

5. **README and documentation drift** — After restructuring, if documentation isn't comprehensively updated to explain modular structure and installation options, users will be confused about which plugins to install; requires complete rewrite, not patches

## Implications for Roadmap

Based on research findings, suggested phase structure follows dependency-safe ordering and isolates validation risk early:

### Phase 1: Multi-Plugin Validation (Critical Risk Retirement)
**Rationale:** Research identified that multi-plugin marketplace.json behavior is structurally supported but untested in production. Validating this FIRST before spending effort on restructuring is critical path. If multi-plugin installs don't work as hypothesized, the entire approach needs reconsideration.

**Delivers:** Proof that marketplace.json with multiple plugin entries actually works; understanding of installation semantics (does installer support plugin dependencies? what's the install syntax?); validated test procedure for phases 5-6.

**Addresses:** Core feasibility assumption from STACK.md (multi-plugin hypothesis has MEDIUM confidence)

**Avoids:** Pitfall #1 (marketplace.json misconfiguration) and #2 (meta-plugin dependency failures) by discovering issues before full restructuring

**Research flag:** This phase should use spike/prototype approach — create 2 minimal dummy plugins, test installation, document actual behavior vs hypothesized

### Phase 2: Path Audit and Inventory
**Rationale:** Before moving any files, catalog exactly what exists and where it needs to go. Research identified 4 distinct path reference patterns; this phase confirms none are missed.

**Delivers:** Complete inventory of commands (27), skills (9), agents (3); map of which files go to which plugins; identification of all absolute path references; verification that expertise loading uses runtime discovery.

**Addresses:** Feature #4 (no internal path breakage) and #5 (single source of truth)

**Avoids:** Pitfall #5 (skills router pattern breaking) and #7 (expertise graceful skip issues)

**Research flag:** Standard pattern — grep/search operations, no novel research needed

### Phase 3: Independent Plugin Creation (Low-Risk Batch)
**Rationale:** Research showed 7 plugins have no cross-dependencies and can be created in any order. Batch these together as pure mechanical work.

**Delivers:** Completed plugin structures for thinking-models, research, productivity, ralph, debugging, planning, and 3 expertise packs (7 total); each with own plugin.json and isolated directories.

**Addresses:** Features #1 (independent installation), #6 (semantic versioning), #7 (clear naming)

**Avoids:** Pitfall #9 (git history loss) by using git mv consistently

**Research flag:** No research needed — pure implementation following documented structure

### Phase 4: Extension Builder (Complex Single Plugin)
**Rationale:** Extension-builder contains 9 commands, 6 skills, and 3 agents with internal dependencies (commands invoke agents). Isolate this as separate phase since it's the largest and has command→agent references to validate.

**Delivers:** Completed extension-builder plugin with all audit commands, creation skills, and auditor agents properly linked.

**Addresses:** Feature #4 (no path breakage) for command→agent invocation pattern

**Avoids:** Pitfall #6 (auditor agent references breaking)

**Research flag:** May need validation testing of agent invocation post-restructure if Phase 1 validation didn't cover this

### Phase 5: Marketplace Configuration
**Rationale:** Must happen after all 9 plugin directories exist so source paths can be validated. This phase creates the marketplace.json with 10 entries (9 modules + meta).

**Delivers:** Root marketplace.json listing all plugins with correct source paths; meta-plugin plugin.json with dependency array; all manifests validated with `claude plugin validate`.

**Addresses:** Feature #2 (all-in-one backwards compatibility) via meta-plugin

**Avoids:** Pitfall #1 (source path misconfiguration) and #2 (meta-plugin failures) through explicit validation

**Research flag:** No additional research — apply learnings from Phase 1 validation

### Phase 6: Selective Installation Testing
**Rationale:** This is where the entire value proposition gets validated. Research emphasized that testing only meta-plugin install misses the point of modular architecture.

**Delivers:** Test matrix covering individual plugin installs, planning without expertise, debugging without expertise, extension-builder audit commands, install order variations, uninstall cycles.

**Addresses:** Feature #3 (graceful missing dependencies), #11 (plugin isolation testing)

**Avoids:** Pitfall #4 (testing only happy path) and #10 (missing selective install testing)

**Research flag:** Standard testing — no novel research, but thorough execution critical

### Phase 7: Documentation Overhaul
**Rationale:** Research found that documentation drift is a TOP 5 risk. Complete rewrite required, not patches, because structure changes fundamentally.

**Delivers:** Updated root README explaining modular structure and installation options; plugin-level READMEs; decision flowchart for which plugins to install; updated skill READMEs removing broken cross-references.

**Addresses:** Features #8 (dependency declaration), #12 (migration guide), #14 (recommended bundles)

**Avoids:** Pitfall #8 (documentation drift causing user confusion)

**Research flag:** No research needed — documentation task

### Phase 8: Upstream Proposal Preparation
**Rationale:** Final validation before proposing to glittercowboy/taches-cc-resources upstream. Research emphasized this is brownfield restructuring targeting a PR, so backwards compatibility and evidence of validation are critical.

**Delivers:** MIGRATION.md documenting changes; validation evidence (screenshots of working installs); PR description with rationale; verification of git history preservation.

**Addresses:** All table stakes features proven functional

**Avoids:** Pitfall #9 (git history loss) and ensures upstream acceptance

**Research flag:** No research — final QA pass

### Phase Ordering Rationale

This phase structure front-loads validation risk (Phase 1) to avoid wasted work if multi-plugin behavior doesn't match hypothesis. Phases 2-4 are pure implementation with no unknowns. Phase 5 applies validated patterns. Phase 6 provides thorough testing before documentation. Phase 7-8 are polish and preparation for upstream contribution.

Dependencies respected:
- Phase 1 must succeed for project to continue
- Phases 3-4 can run in parallel (independent plugins)
- Phase 5 requires all plugins to exist (validates source paths)
- Phase 6 requires Phase 5 complete (tests installation)
- Phase 7 requires Phase 6 insights (documents actual behavior)

Architecture patterns followed:
- Flat multi-plugin structure from ARCHITECTURE.md
- Convention-based discovery from STACK.md
- Graceful degradation from FEATURES.md

Pitfall avoidance strategy:
- Early validation retires marketplace.json risk
- Path audit prevents broken references
- Comprehensive test matrix catches selective install issues
- Documentation rewrite prevents user confusion

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 1:** Multi-plugin validation spike may reveal unexpected Claude CLI behaviors requiring investigation (e.g., install syntax differs from hypothesis, dependency resolution works differently)

Phases with standard patterns (skip research-phase):
- **Phase 2:** Path audit — standard grep/inventory work
- **Phase 3:** Independent plugins — apply documented structure mechanically
- **Phase 4:** Extension builder — same pattern as Phase 3, just larger
- **Phase 5:** Marketplace config — apply Phase 1 learnings
- **Phase 6:** Testing — execute test matrix systematically
- **Phase 7:** Documentation — writing task, not research
- **Phase 8:** Upstream prep — QA and presentation

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Plugin structure documented and validated with CLI tools; no build requirements confirmed |
| Features | HIGH | Table stakes and anti-features clearly identified; priority ranking based on ecosystem patterns |
| Architecture | MEDIUM | Flat multi-plugin structure is logical and validated locally; install semantics inferred from docs but multi-plugin behavior untested in production |
| Pitfalls | HIGH | Analysis drew from VSCode, npm, WordPress, Obsidian plugin ecosystems; risks well-characterized |

**Overall confidence:** MEDIUM

The confidence is MEDIUM rather than HIGH solely because the core multi-plugin installation behavior is untested. marketplace.json validates, directory structure is sound, and path references are analyzed comprehensively — but until Phase 1 validation actually installs multiple plugins from a single repo, there's risk the hypothesis doesn't match reality.

### Gaps to Address

Areas where research was inconclusive or needs validation during implementation:

- **Multi-plugin installation syntax** — Does `claude plugin install taches:thinking-models` work, or must it be `claude plugin install taches-thinking-models`? Does the colon have semantic meaning or is it just part of the string? MUST be answered in Phase 1.

- **Meta-plugin dependency mechanism** — How does plugin.json express "this plugin depends on these other plugins"? The dependencies field exists but syntax is undocumented. Phase 1 validation should test this explicitly.

- **Plugin name collision resolution** — If two plugins define the same command name, which wins? Last installed? Alphabetical? Error? Current project doesn't have collisions but future-proofing requires understanding this.

- **Agent invocation from plugins** — Commands reference agents with `allowed-tools: Skill(subagent:skill-auditor)` syntax. Does this work when both command and agent come from a plugin install, not root-level files? Phase 4 must validate this.

- **Expertise auto-loading error handling** — create-plans and debug-like-expert use `ls ~/.claude/skills/expertise/ 2>/dev/null`, but do they handle empty results gracefully? Phase 6 testing must include installing planning WITHOUT any expertise packs.

- **Git history preservation across moves** — Does `git mv skills/create-plans plugins/planning/skills/create-plans` preserve `git log --follow` history correctly? Test in Phase 3 before full restructuring.

## Sources

### Primary (HIGH confidence)
- Context7 `/anthropics/claude-code` documentation — Plugin directory structure, plugin.json schema, command/skill/agent discovery conventions
- Claude Code v2.1.37 CLI validation — `claude plugin validate` confirmed marketplace.json format, tested on existing taches-cc-resources manifest
- Current taches-cc-resources repository structure — Empirical analysis of existing commands (27), skills (9 + 3 expertise packs), agents (3)

### Secondary (MEDIUM confidence)
- Multi-plugin repository pattern inference — marketplace.json supports multiple entries with distinct source paths (validates successfully but untested in production)
- Plugin installation path semantics — Observed that subdirectory structure is preserved during install (inferred from documented conventions, not explicitly stated)
- Meta-plugin aggregation approach — Hypothesis based on plugin.json dependency field existence (field is documented but usage examples not found)

### Tertiary (LOW confidence)
- Namespaced install syntax (`taches:plugin-name`) — No documentation confirming colon has semantic meaning vs being part of string
- Install cache location — No `~/.claude/plugins/` directory found; components may merge into `~/.config/claude/` or cache elsewhere (installation internals not documented)
- Wildcard path support in plugin.json — Custom paths like `"commands": ["./plugins/*/commands"]` may not expand (undocumented feature, likely unsupported)

---
*Research completed: 2026-02-09*
*Ready for roadmap: yes*
