# Working on this repository

This is the TALXIS plugin marketplace for coding agents: `.claude-plugin/marketplace.json`
at the root, one plugin per directory under `plugins/`, each plugin holding
`skills/<name>/SKILL.md` skills plus dual manifests (Agent Plugins 1.0 + Claude Code).

Rules:

1. `plugin.json` and `mcp.json` are the source of truth. `.claude-plugin/plugin.json`
   and `.mcp.json` are **generated** — run `node scripts/generate-manifests.mjs` after
   editing a source manifest and commit the output.
2. Before committing, both must pass:
   `node scripts/generate-manifests.mjs --check && node scripts/validate.mjs`
3. Follow the skill authoring standard in [CONTRIBUTING.md](CONTRIBUTING.md):
   skills are named by universal developer intent (not platform jargon), steer the
   agent to `txc` discovery commands instead of duplicating parameters, contain zero
   toolchain prose, and push detail into `references/` files that carry a mandatory
   "Needed because / Remove when" header naming the txc fix in
   [TOOLING-BACKLOG.md](TOOLING-BACKLOG.md) that makes them deletable.
4. Directory name == plugin name == marketplace entry name, always.
5. `version` is bumped only in `plugin.json` (major: skill removed/renamed; minor:
   skill added; patch: fixes).
6. `plugins/implement/skills/frontend/references/base-controls/` documents the
   `@talxis/base-controls` library and follows its releases, not txc; it is exempt from rule 3's
   header. A change to it bumps the plugin like any other.
7. Source knowledge lives in [TALXIS/alm-lab](https://github.com/TALXIS/alm-lab)
   (`.lab-scripts/` checkpoints and scaffold scripts) — extract exact `txc` commands
   from there, never invent parameters.
