> **Needed because:** the BDD scaffold/run sequence and binding scope are not surfaced by txc help.
> **Remove when:** txc surfaces sequences in help/docs (T12), and the UI test templates are fixed
> (TALXIS/tools-devkit-templates#182, TALXIS/tools-cli#207).

# UI testing with Playwright + Reqnroll

**Contract:** when this task ends, `<ui test project>` exists with at least one feature
file, and `dotnet build "<ui test project>"` passes. Where the machine allows it,
Playwright browsers are installed too. Scaffolding and building are local; `dotnet test` runs against the
live environment configured in `appsettings.json`.

**What the template covers.** `pp-test-ui` ships frozen step bindings (under
`Support/Bindings/`) for model-driven app surfaces: forms, views, the command bar,
and navigation. They navigate via the model-driven URL shape
(`main.aspx?appname=...`), so they only work for model-driven apps. Custom apps
(code apps — standalone SPAs) need hand-authored step definitions; put those in
`StepDefinitions/` to signal "ours, not template-shipped".

## Step 1 — Scaffold the test project

Resolve `<ui test project>` per the `init` skill's `workspace-layout` reference file
(default `src/Tests.UI`; an existing repository's names win). Scaffold `pp-test-ui`
into it and `dotnet sln add` it (the template does not add itself).
No `Features/` folder exists yet.

## Step 2 — Add a feature file

One `.feature` file per product feature under test, PascalCase name — scaffold `pp-test-ui-feature` into
`<ui test project>` with `--param "name=<FeatureName>"` (`parameter list` shows no
parameters for this template). It creates an empty `Feature: <FeatureName>` stub in
`<ui test project>/Features/` — write the real scenarios into it. The same command also
drops a `Calculator.feature` sample there (and its `.feature.cs`); delete it, its steps
are unbound. Reqnroll generates the `.feature.cs` designer
file from it at build time; nothing else to create.

## Step 3 — Write scenarios (BDD discipline)

Scenarios speak business language so domain experts can read and challenge them:

- **Given** sets context, **When** is one action, **Then** is an observable outcome.
- 3–5 steps per scenario, total.
- Selectors and waits live in step definitions, never in feature files.
- Prefer `data-*` / test-id selectors over display text — display text breaks with
  localization.
- Never hard-sleep — wait for a specific element instead.

- Data in a shared environment drifts: read a value from the UI first and assert relative to it
  (the count before and after), not against a fixed number.

**Tags.** A scenario that needs a live environment carries `@live`. The template's own sample is tagged
`@live @ignore`, so an offline `dotnet test` stays green; add `@ignore` only while a scenario cannot run yet.

**Model-driven steps** must use the frozen phrases of `Support/Bindings/` word for word (`{string}` is a
quoted value, `{word}` the attribute type, e.g. `text`); an unmatched step fails the run
(`missingOrPendingStepsOutcome: Error`). Phrases as of `pp-test-ui` 1.26.1 (the files are the authority):

- navigation: `I am logged in as {string}`, `I open the {string} app`, `I navigate to {string} > {string}`
  (also `> {string} > {string}`), `I click on {string} in the sitemap`, `I switch to the {string} app`,
  `I search for {string} in global search`
- views: `I switch to the {string} view`, `I open the record at row {int}`, `I select the record at row {int}`,
  `I search for {string} in the grid`, `I sort the grid by {string}`, `I should see the {string} view`,
  `the grid should contain {int} records`, `the grid should contain a record with {string} equal to {string}`.
  Rows are **0-based**: row 0 is the first record (the grid's `row-index` attribute).
- forms: `I enter {string} into the {string} {word} attribute`, `I clear the {string} {word} attribute`,
  `I select {string} in the {string} optionset attribute`, `I search for {string} in the {string} lookup
  attribute`, `I select the first result in the {string} lookup`, `the {string} attribute should contain
  {string}` / `should be empty` / `read-only` / `required` / `optional` / `visible` / `hidden`
- tabs: `I open the {string} tab`, `I collapse the {string} section`, `I expand the {string} section`,
  `the {string} tab should be visible` / `hidden`
- command bar: `I click {string} on the command bar`, `I save the record`, `I save and close the record`,
  `I delete the record`, `the record should be saved successfully`, `the form should not be dirty`

**Code-app steps** are yours: write them as C# classes in `<ui test project>/StepDefinitions/` following
the same rules. Read the app's base URL from `TXC_CODEAPP_URL`, defaulting to the Vite dev server
(`http://localhost:5173`), and select elements by the `data-testid`s the app sets (`frontend` skill,
code-apps reference).

## Step 4 — Configure

`<ui test project>/appsettings.json` holds the Dataverse environment URL, app name, and Playwright
options. Every setting can be overridden per run with a `TXC_`-prefixed operating-system
environment variable (the keys are in the file; the `TXC_` variables are read in
`Support/TestConfiguration.cs`).

**No app yet.** When the repository has no model-driven app, `EnvironmentUrl` and `AppName` in
`appsettings.json` and the sitemap path in a feature (`I navigate to "<Area>" > "<Subarea>"`) are
placeholders. Leave them visibly marked, tell the user which values are missing, and don't invent them.

`StorageStatePath` must be an **absolute** path — relative paths resolve from the
test binary output directory (`bin/Debug/<tfm>/`) and are silently ignored by
Playwright. Set `TXC_STORAGE_STATE_PATH` at run time for a portable override.

Headless runs need a captured auth state (on a machine with a display):

```
playwright-cli open --browser=msedge --headed <env-url>
playwright-cli state-save <ui test project>/auth-state.json
playwright-cli close
```

Never commit `auth-state.json` — it holds live session cookies. The template's
`.gitignore` only covers `playwright-auth-state.encrypted`, so add this file to it.

## Step 5 — Build and install browsers

```
dotnet build "<ui test project>"
pwsh "<ui test project>/bin/Debug/<tfm>/playwright.ps1" install chromium
```

The build emits `playwright.ps1`; `<tfm>` is the target framework directory the
build created under `bin/Debug/` (e.g. `net8.0`). The build must pass before you
finish.

## Step 6 — Run

```
dotnet test "<ui test project>" --configuration Release
```

The scaffold's `Tests/` folder holds offline tests (binding patterns, helpers) that run without an
environment: with the live scenarios on `@ignore`, this run proves the project and its bindings resolve.

Headless (CI, Codespaces): set `TXC_HEADLESS=true` in the environment.

## Step 7 — CI workflow (optional)

Live runs need the captured auth state, so keep the workflow manual
(`workflow_dispatch`) until state handling in CI is decided. `.github/workflows/test.yml`
(substitute `<ui test project>` with its real folder, see Step 1):

```yaml
name: test
on:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.x'
      - run: dotnet test <ui test project> --configuration Release
        env:
          TXC_HEADLESS: 'true'
```

## Pyramid note

UI tests are the top of the test pyramid, not the whole pyramid: keep fast unit
layers underneath (FakeXrmEasy plugin tests, Jest script tests) as required PR
checks, and keep the UI suite thin — key user journeys, not field-by-field coverage.
