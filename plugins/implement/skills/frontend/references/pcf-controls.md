> **Needed because:** the attach + client-library wiring sequence is not surfaced by txc help.
> **Remove when:** txc surfaces sequences in help/docs (T12).

# Attach a packaged PCF control

**Contract:** when this task ends, the control overlay is written into the form's
FormXml under `<ui solution>` and `dotnet build` passes. Nothing is deployed —
local only. Cloud only enters at deploy time (see the deployment-order rule at the end).

`txc workspace control attach` is manifest-driven: the CLI pulls the control's Package
Deployer package from nuget.org by its NuGet package id (latest version, nothing downloaded by hand), reads the
parameter schema straight from the control's own `ControlManifest.xml`, validates the
values you pass, and writes a `controlDescriptions` overlay into the form — one
`customControl` block per form factor. Unspecified parameters keep the manifest defaults.
No per-control template is needed.

The TALXIS Grid and VirtualDataset are built on `@talxis/frontend`. What their bindings
and scripts mean is in [talxis-frontend-level-client-script.md](talxis-frontend-level-client-script.md)
and [talxis-frontend-dataset-pcf.md](talxis-frontend-dataset-pcf.md); this file
only attaches them.

## Step 1 — Gather inputs (once)

1. **Entity logical name** — e.g. `<prefix>_<entity>`
2. **Form** — recover the form GUID from the FormXml file name (form GUIDs are not
   persisted elsewhere): the file at
   `<ui solution>/Entities/<prefix>_<entity>/FormXml/main/{<guid>}.xml`,
   base name with braces trimmed.
3. **Target control** — the id of the form control to overlay. The Grid overlays a
   subgrid, e.g. `subgrid` (a subgrid created by `pp-form-subgrid` keeps its binding —
   view and `RelationshipName` are copied into the attached control, nothing patched by
   hand). VirtualDataset overlays a text column's field instead: its records come from
   its own `Views` binding, not from a view.
4. **NuGet package** — the control's package id, e.g. `TALXIS.Controls.Grid.Package`.
5. **Parameters** — from the control's manifest. Which ones a task needs, their defaults,
   and the JSON shapes of `Columns`, `GridColumns` and `Views`: `talxis-frontend-dataset-pcf.md`, "Bindings".

## Step 2 — Config script (only when no binding does it)

The control calls one function in a web resource on every load, through
`Xrm.Utility.executeFunction`: it loads the web resource itself, so the form needs no
library or onLoad handler for it. Write it in the scripts project (`form-scripts`
reference) and export it from `src/index.ts`, so `ClientApiFunctionName` is its path from
the bundle's global, e.g. `<Namespace>.GridApi.onDatasetControlInitialized`.

Typings only, nothing ends up in the bundle; React 17 is listed so npm resolves the
library's peers:

```
cd <scripts project>
npm install --save-dev @talxis/frontend react@17 react-dom@17
```

```ts
import type { IPcfDatasetScriptParameters, IPcfBoundDatasetConfig } from '@talxis/frontend';

export const onDatasetControlInitialized = async ({ datasetControl, config, setConfig }: IPcfDatasetScriptParameters<IPcfBoundDatasetConfig>) => {
    datasetControl.controls.observe('grid', grid => { /* hooks */ });
    setConfig(config);
};
```

VirtualDataset takes `IPcfVirtualDatasetConfig`. `setConfig` must run on every load, or
the control stays on its skeleton; the rest of the script's rules are in
`talxis-frontend-level-client-script.md`, "Check before you hand it over".

## Step 3 — Attach

Example: TALXIS Grid on a subgrid, grouped by one column, summing another, with a
hidden column feeding a script rule:

```
txc workspace control attach --output "<ui solution>" --entity "<prefix>_<entity>" --form-id <form-guid> --target-control "subgrid" --package TALXIS.Controls.Grid.Package --param "Columns=<columns-json>" --param "EnableGrouping=true" --param "EnableAggregation=true" --param "EnableOptionSetColors=true" --param "ClientApiWebresourceName=<prefix>_main.js" --param "ClientApiFunctionName=<Namespace>.GridApi.onDatasetControlInitialized" --force
```

`<columns-json>` shape (pass as one line, quoted for your shell):

```json
[
  { "name": "<prefix>_groupcolumn", "grouping": { "isGrouped": true } },
  { "name": "<prefix>_numbercolumn", "aggregation": { "aggregationFunction": "sum" } },
  { "name": "<prefix>_hiddencolumn", "isHidden": true }
]
```

`Columns` says what a column is; how the grid draws it (pinning, width, alignment) goes in
`GridColumns` (`talxis-frontend-dataset-pcf.md`, "Columns: what goes where"). A column in `Columns` that is
not `isVirtual`, and any column a script reads, must exist in the subgrid's view — add
missing `<cell>`/`<attribute>` entries to the SavedQuery XML first. Omit the two
`ClientApi*` params when Step 2 was skipped.

## Step 4 — Validate

```
dotnet build
```

## Step 5 — Deployment order (do not skip in the summary)

The patched form now references the control, so at deploy time the control's NuGet package
(e.g. `TALXIS.Controls.Grid.Package`) must be imported into the environment **before**
the repository's own Package Deployer package — importing by name, no version pinned. Record this dependency
now; the `deploy` skill honors it when the time comes. Nothing was deployed here.
