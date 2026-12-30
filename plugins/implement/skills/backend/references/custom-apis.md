> **Needed because:** `txc docs get custom-api-development` describes the files but not which verbs to use, when to bind,
> function or action, or what a second call does; its naming example (`prefix_CalculateDiscount`) is not the default
> below; nothing checks a name that can never be changed; and `pp-api-endpoint` writes a root component that fails the
> solution build.
> **Remove when:** that guide carries this convention and the build can check new names against it (T39), and the
> template leaves the root component out (T40).

# Custom APIs: name and shape

**Contract:** when this task ends, each new Custom API is in `<logic solution>/customapis/`, its name and shape follow
the repository's convention (or, if it has none, the default below), and `dotnet build` passes. Local only — nothing is
deployed.

A Custom API is an operation of your own that apps, flows and other programs can call: a definition in a Dataverse
solution plus a plugin class that does the work. Its unique name is also its address,
`POST /api/data/v9.2/<unique name>`.

**Settle these first.** The unique name, the binding, function or action, and each parameter's name, type and
optionality [cannot be changed after creation](https://learn.microsoft.com/power-apps/developer/data-platform/create-custom-api-solution#update-a-custom-api-in-a-solution).
Correcting one means a new API and moving every caller.

## Step 1 — Find the repository's convention

The same precedence as for layout and names ([workspace-layout](../../init/references/workspace-layout.md#precedence)):

1. **The repository's existing convention.** Read its docs (`README.md`, `AGENTS.md`, `docs/`), then the names that
   exist (the folder name is the unique name):

   ```
   git ls-files "*customapis/*/customapi.xml"
   ```

   Follow all of it: casing, word order, verbs, parameter names, binding, function or action. Do not mix in rules
   from the default below, and never rename or recreate an existing API to match it. If the existing names are
   inconsistent, follow the majority in the same module (the solution or table you work in; if it has no Custom API
   yet, the whole repository) and tell the user.
2. Otherwise, an explicit instruction from the user.
3. Otherwise, the default below — meant for a repository with no convention yet.

With 1 or 2, skip to Step 4; Steps 2 and 3 only fill in what that convention leaves open.

## Step 2 — Default name

Write the name as a path: first what you work with, last what you do with it. The underscore does the job of the slash;
`<prefix>` is the publisher prefix (`contoso` in the examples).

```
<prefix>_<resource>_<verb>                      contoso_invoice_approve
<prefix>_<resource>_<subresource>_<verb>        contoso_invoice_line_retrievemultiple
```

- Lowercase letters and digits. The underscore only separates segments; words inside one are joined (`purchaseorder`).
- The last segment is the verb, the others are nouns: singular, three at most, normally the table's name without its
  prefix. A sub-resource goes under the parent it cannot exist without.
- No caller, receiver, module, customer or technology in the name: they change, the name can't. No `by`, `for`,
  `from`: what follows them is a parameter.
- One API does one thing. If one call has to do two (create and send), name it after the stronger one (`send`).
- An event (a Custom API without logic that others subscribe to) ends in a past participle: `contoso_invoice_paid`.

**Verbs are Dataverse's own words** where it has one, in lowercase, so nobody who knows its messages (`Retrieve`,
`RetrieveMultiple`, `Assign`, ...) learns a second vocabulary. Use one of these six whenever it is true:

| Verb | Does | Called again |
|---|---|---|
| `create` | creates one or more records and nothing else | with the same key it returns the existing record and changes nothing |
| `retrieve` | returns one record with its parts (an order with its lines); an error if there is none | — |
| `retrievemultiple` | returns any number of records, none is an empty list; filters are parameters | — |
| `update` | changes only the values sent; an error if there is no such record | same result |
| `upsert` | updates the record with the given key, creates it if there is none | same result, new values overwrite |
| `delete` | removes one record | no error |

Dataverse's own `Create` fails on a known key; here it returns the record, so that a repeated call is safe. Otherwise
use one of these:

| Verb | Means |
|---|---|
| `approve`, `reject` | a decision by someone with the right to make it |
| `assign` | gives a record to another owner (a user or a team) |
| `associate`, `disassociate` | links two existing records, removes the link |
| `cancel` | ends something before it is finished |
| `close`, `reopen` | ends something finished, takes that back |
| `expire` | ends the validity of something |
| `merge`, `split` | makes one record of several, several of one |
| `clone` | makes a new record with the content of another |
| `convert` | makes a record of another type from this one (an order from a quote) |
| `restore` | brings back a deleted record |
| `send` | something leaves the system |
| `import`, `export` | moves many records in, or out, at once (usually a file) |
| `calculate` | returns a computed value and stores nothing |
| `recalculate` | computes stored values again and stores them |
| `validate` | says whether something would pass, changes nothing |
| `preview` | returns what a change would do, changes nothing |

No verb fits? Take the word of the [Dataverse message](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/reference/actions)
for that operation, with the same meaning. Only if there is none, use one word the business uses, and tell the user.

| Not | Use |
|---|---|
| `get`, `fetch`, `read`, `load` | `retrieve` |
| `list`, `find`, `search`, `query` | `retrievemultiple` |
| `add`, `insert`, `register`, `generate` | `create`, or `associate` for an existing record |
| `set`, `change`, `edit`, `modify` | `update` |
| `remove`, `clear` | `delete`, or `disassociate` |
| `save`; `copy`; `check`, `verify` | `upsert`; `clone`; `validate` |
| `process`, `handle`, `execute`, `run`, `manage` | what really happens |

| Don't | Do | Why |
|---|---|---|
| `contoso_sendinvoices` | `contoso_invoice_send` | sorts away from the other invoice APIs |
| `contoso_approve` | `contoso_invoice_approve` | approve what? |
| `contoso_getorderdataforprinting` | `contoso_order_retrieve` | verb, object and purpose in one word |
| `contoso_order_get_by_number` | `contoso_order_retrieve`, parameter `orderNumber` | the key is a parameter |
| `contoso_order_set_shipped` | `contoso_order_status_update`, parameter `status` | the value is a parameter |

## Step 3 — Default shape

- **Unbound** (binding type Global). A bound API puts a table and a record id into the caller's URL, and an unbound one
  can do everything a bound one can. Bind only when your own form or button is the only caller, it works on exactly one
  record, and that record's table is the resource in the name.
- **An action, also for reading.** A function is a GET with every parameter in the URL (limited length, escaping) and
  Power Automate cannot call it. Use one only for an internal read with a few simple parameters.
- **Verbs that read never write**, not even a status or a "last read" date: `retrieve`, `retrievemultiple`, `export`,
  `calculate`, `validate`, `preview`. Nearly every call is a POST, so the verb is all the caller has to go by.
- **Callers repeat calls** after a timeout. `create`, `upsert` and `import` take a key the caller already has (an order
  number, a message id). The description of every API that changes data says what a second call does.
- **Several records in one call** are all or nothing, with a documented maximum.
- **Long work:** a plugin has two minutes. An API that only starts a job keeps its verb (no `start`, no `Async`) and
  returns the job's status.
- **Parameters** are camelCase nouns (`invoiceId`, `orderNumber`, `approvedDate`), never a column's logical name or a
  choice's number. A parameter added later has to be optional.
- **A breaking change** (something removed, renamed, newly required, or with another meaning) is a new API with `_v2` at
  the end. The old one stays until its last caller has moved.

## Step 4 — Create and check

`txc docs get custom-api-development` has the steps (template `pp-api-endpoint`; `ApiLogicalName` is the name without
the prefix, e.g. `invoice_approve`). Where its naming example differs from the convention you settled on, the convention
wins. The template creates an unbound action. Then check:

- The folder under `customapis/`, `uniquename` and `<name>` in `customapi.xml` are the same text; no placeholder
  `StringParameter` or `StringProperty` is left.
- `Other/Solution.xml` has no `<RootComponent type="10421" …/>` for the API. The template (1.26.1) adds one and the build
  then fails with "root components are not defined in customizations"; delete the line, the folder is enough (T40).
- `dotnet build` passes.

## Summary

Report each API's name, binding, function or action and parameters, which convention you followed and where you found
it, that `dotnet build` passed, and that the names are final from the first deployment on.
