# punk-skillz

## What This Is

Personal Claude Code plugin collection. Plugins are vendored, tweaked, and composed in a single repository with a marketplace.json that lets users install individual plugins or subsets. Currently ships 2 active plugins (thinking-models, debugging) with the modern-python plugin in development.

## Core Value

Modular plugin architecture — install exactly the tools you want without getting everything bundled together.

## Requirements

### Validated

- ✓ Multi-plugin marketplace.json installs individual plugins correctly from a single repo — v1.0
- ✓ Plugin install syntax works with `plugin@marketplace` format — v1.0
- ✓ Each plugin has its own `.claude-plugin/plugin.json` with name, description, version — v1.0
- ✓ Each plugin directory contains only its own commands/, skills/, agents/ — v1.0
- ✓ No resource file duplicated across plugins — v1.0
- ✓ Root marketplace.json lists all plugin entries with correct source paths — v1.0
- ✓ Each plugin installs independently without errors — v1.0
- ✓ Uninstalling one plugin does not affect others — v1.0
- ✓ Internal skill path references work after install from new locations — v1.0
- ✓ Planning/debugging skills work without expertise packs (graceful degradation) — v1.0
- ✓ README updated with modular structure and per-plugin install commands — v1.0
- ✓ Repository unforked and rebranded as punk-dev-robot/punk-skillz — v1.0

### Active

(None — define for next milestone with `/gsd:new-milestone`)

### Out of Scope

- Hard dependencies between plugins — defeats modular architecture purpose
- Custom dependency resolution / package manager — graceful degradation handles this
- Plugin versioning constraints — adds complexity without value
- Separate repositories per plugin — single repo with multi-plugin marketplace is simpler
- Build/packaging tooling — plugins are convention-based markdown, no build needed

## Context

Shipped v1.0 with 2 active plugins (thinking-models, debugging) in a modular marketplace. 7 vendored plugins removed during v1.0 (expertise-ios, expertise-macos, expertise-n8n, extension-builder, planning, productivity, ralph) — the repository was restructured from a fork of glittercowboy/taches-cc-resources into an independent collection.

Repository: punk-dev-robot/punk-skillz
Tech: Claude Code plugin system (marketplace.json + plugin.json conventions)
Current plugins: thinking-models, debugging, modern-python (WIP)

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Single repo, multi-plugin | Plugin system supports this via marketplace.json — avoids repo sprawl | ✓ Good — works well |
| Functional grouping | Aligns with how users think about the tools | ✓ Good |
| Graceful skip for optional deps | Simpler than dependency management | ✓ Good — validated in Phase 6 |
| Modular-only (no meta-plugin) | `dependencies` field unsupported by Claude Code, maintaining dual approach doubles work | ✓ Good — clean architecture |
| Install syntax: plugin@marketplace | Only supported format (colon syntax fails) | ✓ Good — documented |
| Unfork + rebrand as punk-skillz | Taking ownership rather than upstream PR | ✓ Good — full control |
| Copier for Python project scaffolding | Modern cookiecutter successor, YAML config, built-in template updates | — Pending (modern-python WIP) |

## Constraints

- Must work within Claude Code's existing plugin install mechanics
- Plugins are convention-based markdown — no build step
- marketplace.json source paths require full relative paths (e.g., `./plugins/name`)

---
*Last updated: 2026-02-14 after v1.0 milestone*
