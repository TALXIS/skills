# implement

Build TALXIS / Power Platform apps in a local-first monorepo. One skill per
developer intent — each steers the agent to the
[TALXIS CLI (`txc`)](https://github.com/TALXIS/tools-cli) for the *how* and carries
only what the CLI can't answer yet. The plugin ships skills only: the agent runs `txc`
as a CLI, there is no MCP server to register.

| Skill | Use when… |
|---|---|
| `init` | starting work in a repository: the machine's tools, orient in an existing one, scaffold a new one |
| `data-model` | creating database tables, columns, relationships, enumerations |
| `backend` | server-side validation, automation, business rules |
| `frontend` | screens, pages, forms, lists, navigation, UI components; UI built with `@talxis/base-controls` and the TALXIS Grid and VirtualDataset PCFs |
| `security` | roles, permissions, who-can-do-what |
| `test` | unit tests and end-to-end UI tests |
| `deploy` | environments, deploying, release pipeline |

Each skill's `references/` holds detailed recipes that exist only because of a
current `txc` gap — every file names the fix that deletes it
(see [TOOLING-BACKLOG.md](../../TOOLING-BACKLOG.md)). The exception is
`frontend/references/base-controls/`, the knowledge base of the `@talxis/base-controls` library.

## Install

```
/plugin marketplace add TALXIS/skills
/plugin install implement@talxis
```
