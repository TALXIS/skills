# Tooling backlog

The design principle of this repo: **move engineering out of markdown and into the
tools.** Every workaround a skill has to describe is a defect here. Each item below
should become a [tools-cli](https://github.com/TALXIS/tools-cli)
issue; when it ships, the corresponding skill prose gets deleted.

| # | Improvement | Replaces | Status |
|---|---|---|---|
| T2 | `txc workspace init` — one command: `.slnx` + NuGet.config + Packages.Main (+ optional segmented solutions) | Most of the `init-repo` skill body (CP02 + 03a) | proposed |
| T3 | `pp-entity-view` accepts a columns parameter and emits complete `layoutxml` + `fetchxml` | alm-lab's `Add-ViewColumns` post-patch (05d) | proposed |
| T4 | Component-create commands print created artifacts (incl. GUIDs) as JSON; accept `--param FormId` consistently | PowerShell GUID pre-generation choreography (05c/05d) | proposed |
| T5 | Fix `pp-plugin-test` template Cleanup post-action | `.template.temp` pre-create workaround (14) | proposed |
| T6 | `dotnet publish` emits `.pdpkg.zip` into `--output` | Hand-copy step in CI build workflows | proposed |
| T7 | `txc workspace validate` — composition/ordering/reference checks as build errors | Component-composition-chain prose (MCP internal skills) | proposed |
| T8 | `txc env logs --type plugin-trace\|flow-runs\|audit\|async --since --status --entity` | opskit Python log scripts + column-list prose | proposed |
| T9 | `txc` emits a machine-readable command schema; CI lints every `txc` invocation in skills against it | Silent command-drift between CLI releases and skills | proposed |
| T10 | Declarative bulk scaffold (`txc workspace apply <manifest>`) | Imperative scaffold sequences (forms alone are ~800 lines of calls in alm-lab) | proposed |
| T11 | Intent-oriented descriptions/tags in `txc component type list` (an agent searching "table", "form", "page" finds the type) | The intent→component-type mapping tables in skills | proposed |
| T12 | Multi-step sequences and worked examples surfaced by the CLI itself (help epilog or docs cross-links from group help) | The sequence sections and most `references/` recipes | proposed |
| T13 | Destructive/read-only/idempotent annotations visible in `--help` (they exist in code but reach only MCP) | Destructive-vs-safe prose in skills | proposed |
| T14 | `txc workspace explain` / `project explain` inspect the actual workspace instead of printing a hardcoded string; the static prose moves into the `init` skill | Static const-string knowledge living in CLI code | proposed |
| T15 | Fix tools-cli README discovery-command paths (`txc workspace component type list` does not exist; real: `txc component type list`, `txc workspace component parameter list`) | Agents copying broken commands from the README | proposed |
| T16 | `txc docs list` exposes the `tags` field already present in its index | Untagged, unfilterable docs listing | proposed |
| T24 | `txc docs get plugin-step-attributes`: the `[PluginStep]` / `[PluginStepImage]` surface (messages with built-in ids, settings, adopting an existing step), today only in the build package README | The attribute rules in `plugin-registration` | proposed |
| T25 | The solution build validates custom connector metadata without TXVAL002 / "root components are not defined in customizations: Type='ECConnector'" warnings | The harmless-warnings note in `custom-connectors` | proposed |
| T26 | A template that scaffolds a CMT data package from the tables in source (schema, records with generated GUIDs, `[Content_Types].xml`), found by `txc component type list --search seed`; `txc docs get data-migration` describes the file format | The `seed-data` reference | proposed |
| T27 | `dotnet build` of the package project refreshes the `.pdpkg.zip` (today only `dotnet publish` does, while the build log says "Zipping Cmt packages") | The publish-only note in `seed-data` | proposed |
| T28 | `pp-app-code` sets `environmentId` (from the selected profile) and a `localAppUrl` matching Vite; txc binds a deployed custom connector to a code app, resolving its environment-specific API name | The Local Play and `pa` binding sections of `code-apps` | proposed |
| T39 | `txc docs get custom-api-development` carries the naming convention for API endpoints (its example is `prefix_CalculateDiscount`) | Most of the `api-endpoints` reference | proposed |
| T40 | `pp-api-endpoint` leaves out the `<RootComponent type="10421">` it adds to `Other/Solution.xml` (the solution build rejects it, `txc workspace validate` does not) | The root-component edit in `api-endpoints` | proposed |
| T41 | `pp-api-endpoint` takes the class that does the work, the inputs and the outputs as parameters (today `<plugintypeid />` stays empty and the inputs and outputs are placeholders) | The class-link edit in `api-endpoints` | proposed |
| T42 | txc lists the components of a type that a repository already has, by name, and `txc component type list` includes `CustomAPI` | Reading folder names in `api-endpoints`, the `--search` note in `backend` | proposed |
