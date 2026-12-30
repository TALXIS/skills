> **Needed because:** `txc docs get custom-api-development` has the steps but no convention for names that can never
> change, and `pp-api-endpoint` writes a root component that fails the solution build.
> **Remove when:** that guide carries this convention (T39) and the template leaves the root component out (T40).

# Custom APIs: name and shape

**Contract:** when this task ends, each new Custom API is in `<logic solution>/customapis/`, follows the repository's
convention (or, if it has none, the default below), and `dotnet build` passes. Local only — nothing is deployed.

Settle the name and shape first: the unique name, binding, function or action, allowed processing step type, and each
parameter's name, type and optionality
[cannot be changed after creation](https://learn.microsoft.com/power-apps/developer/data-platform/create-custom-api-solution#update-a-custom-api-in-a-solution).

## Step 1 — Find the repository's convention

The existing convention wins, then an explicit instruction from the user, then the default in Step 2. Read the
repository's docs and the existing names (the folder is the unique name):

```
git ls-files "*customapis/*/customapi.xml"
```

Follow all of it — casing, word order, verbs, parameters, binding, function or action — and mix nothing in from Step 2.
Never rename an existing API. If the names disagree, follow the majority in the same solution and tell the user.

## Step 2 — Default, only without a convention

`<prefix>_<resource>_<verb>` in lowercase, e.g. `contoso_invoice_approve`: a path with the underscore as its slash, so
words inside a segment are joined.

- **Resource:** the table's name without its prefix, singular. A child table or a part goes under its parent:
  `contoso_purchaseorder_line_create` (table `purchaseorderline`), `contoso_purchaseorder_tax_calculate`. No caller,
  purpose or filter (`_forprinting`, `_bycity`): those are parameters.
- **Verb:** one word, the one the [Dataverse message](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/reference/actions)
  for the operation uses, with its meaning there: `retrieve` (one record), `retrievemultiple`, `create`, `update`,
  `upsert`, `delete`, `assign`, `associate`, `clone`, `send`, `calculate`, `validate`, … Never a synonym (`get`, `list`,
  `add`, `set`, `copy`, `check`). Where Dataverse has none, the word the business uses (`approve`); tell the user.
- **Shape:** unbound and an action, also for reading (Power Automate cannot call a function); parameters in camelCase
  (`invoiceId`).

## Step 3 — Create and check

`txc docs get custom-api-development` has the steps; where its naming differs, the convention from Step 1 or 2 wins.
`ApiLogicalName` is the name without the prefix (`invoice_approve`). Then delete the `<RootComponent type="10421" …/>`
line the template adds to `Other/Solution.xml`: with it the build fails with "root components are not defined in
customizations", and the folder is enough (T40).

## Summary

Report each API's name, binding, function or action and parameters, which convention you followed, that `dotnet build`
passed, and that the names are final once deployed.
