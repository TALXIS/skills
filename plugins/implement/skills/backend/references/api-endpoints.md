> **Needed because:** `txc docs get custom-api-development` has the steps but no naming convention, and txc cannot list
> existing endpoints, link one to its code, or scaffold one that builds.
> **Remove when:** the guide carries this convention (T39) and txc closes those gaps (T40, T41, T42).

# Create an API endpoint

**Contract:** when this task ends, each new endpoint is in `<logic solution>`, named as below, linked to its class, and
`dotnet build` passes. Local only — nothing is deployed.

An endpoint (the platform's Custom API) is an operation other programs call over HTTP. Its public name ends its URL, its
inputs are JSON: `POST <environment URL>/api/data/v9.2/contoso_invoice_approve`. Final once deployed, so settle first:
the name, POST or GET, standalone or on one record (its id in the URL), and each input's and output's name and type.

## Step 1 — Find the repository's convention

The existing convention wins, then the user's explicit instruction, then the default in Step 2. Read the repository's
docs and the existing names: one folder per endpoint in a solution project's `customapis/` (T42).

Follow all of it (casing, word order, verbs, inputs, outputs, POST or GET) and mix nothing in from Step 2. Never rename
an existing endpoint. If the names disagree, follow the majority in the same solution and tell the user.

## Step 2 — Default, only without a convention

`<prefix>_<resource>_<verb>`, lowercase: the publisher prefix, then a path with underscores as slashes; join the words
of one segment.

- **Resource:** the table it works on, singular, without its prefix. A child table or part goes under its parent:
  `contoso_purchaseorder_line_create` (table `purchaseorderline`). A caller, purpose or filter (`_forprinting`,
  `_bycity`) is an input instead.
- **Verb:** the platform's [own word](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/reference/actions):
  `retrieve` (one record), `retrievemultiple`, `create`, `update`, `upsert`, `delete`, `assign`, `clone`, …, never a
  synonym (`get`, `list`, `add`, `copy`). Where it has none, the business's word (`approve`); tell the user.
- **Shape:** standalone and POST, as scaffolded, even to read (Power Automate cannot call GET); the record's id
  is an input. Inputs and outputs in camelCase (`invoiceId`).

## Step 3 — Create and check

1. Write the class that does the work (`plugin-development` reference), without `[PluginStep]`: the endpoint calls it.
   Building `<logic solution>` registers it.
2. Scaffold the endpoint (`pp-api-endpoint`) and replace its placeholder input and output, as
   `txc docs get custom-api-development` says, with the names above.
3. Two edits txc cannot make yet, then `dotnet build`:
   - `customapi.xml`: put the class's `PluginTypeId` (in `PluginAssemblies/*.data.xml`) into the empty `<plugintypeid />`
     as `<plugintypeexportkey>…</plugintypeexportkey>`; left empty, a call runs nothing (T41).
   - `Other/Solution.xml`: delete the `<RootComponent type="10421" …/>` line; the build rejects it (T40).

## Summary

Report each endpoint's URL, inputs, outputs and convention, and that `dotnet build` passed.
