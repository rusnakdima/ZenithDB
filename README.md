# ZenithDB

One console for every database you own.

Bundle id: `com.tcs.zenithdb` · Default platforms: Linux, Windows, Android (macOS opt-in) · **0.1.5 candidate** (`forge@d3094dc2`, `forge-ci@28e9b4c`)

## Features

- Connections to SQLite, PostgreSQL, MySQL and MongoDB, with additional drivers depending on the build
- Local JSON database browsing with a folder picker, all through nosql_orm
- Query workbench with saved queries and query history
- Explorer, schema, indexes and observability pages
- Guest entry and optional Forge sign-in. Database credentials are separate.
- Settings page

## Install

- **KomiStore** - <https://komistore.app/>
- **GitHub Releases** - download the asset for your platform from this repository's Releases page.

## Build from source

ZenithDB is a Forge thin shell: the crate holds no application logic, it only
calls `forge::start("com.tcs.zenithdb")`. Building it needs the `forge` and
`nosql_orm` checkouts beside it (private repositories; CI checks them out with
the organization's `FORGE_CHECKOUT_TOKEN`).

From the Forge workspace root:

```bash
cargo run -p zenithdb
cargo run -p forge-runner -- com.tcs.zenithdb
```

## License

MIT - see [LICENSE](LICENSE).
