# crawdad-mcp-db

A community-maintained database of known MCP (Model Context Protocol)
servers with trust classifications for use by AI agent security tools.

## What this is

The [Model Context Protocol](https://modelcontextprotocol.io) is an open
standard for connecting AI agents to external tools and data sources.
Servers publish a set of *tools* (function-call targets) and *resources*
(readable data) that agents can invoke. The ecosystem spans official
vendor-published servers (Anthropic, Google, Slack, GitHub) and community
implementations (filesystem, fetch, memory, browser automation, databases).

This repo publishes a single JSON file &mdash; [`db.json`](db.json) &mdash;
that catalogs the servers we know about, classifies them by trust level,
and names the tools each server exposes. Security tools that inspect
agent-to-MCP traffic fetch this file to answer "is the agent talking to
a known, trusted MCP server, or something unclassified?"

The primary consumer today is [Crawdad](https://getcrawdad.dev)'s
sidecar, which polls the raw file at
`https://raw.githubusercontent.com/AndrewSispoidis/crawdad-mcp-db/main/db.json`
and uses it to flag unknown servers during MCP guard evaluation. Other
security tools are welcome to use it; the format is documented below and
licensed CC&#8209;BY compatible (MIT, with attribution appreciated).

## Schema

```json
{
  "version": "1.0.0",
  "updated": "2026-04-21",
  "servers": [
    {
      "name": "Human-readable server name",
      "url_patterns": ["https://host/*", "stdio://pkg-name"],
      "publisher": "Organization or individual",
      "category": "ai_provider | productivity | dev_tools | …",
      "trust_level": "trusted | community | unknown | suspicious",
      "description": "One sentence about what this server does",
      "tools": ["tool_name", "…"],
      "verified": true,
      "added": "YYYY-MM-DD"
    }
  ]
}
```

### Trust levels

| Level         | Meaning                                                              |
| ------------- | -------------------------------------------------------------------- |
| `trusted`     | Published by a major platform vendor. Source code or binary signed by the publisher. Used here for first-party servers from Anthropic, Google, GitHub, Slack, Stripe, AWS, etc. |
| `community`   | Open-source, maintained by a recognized community (e.g. the `modelcontextprotocol` org, well-known individuals). Widely used. Source is reviewable. |
| `unknown`     | Server is known to exist but has not been classified yet. Agents should treat it with caution until reviewed.                                   |
| `suspicious`  | Known security concerns &mdash; unsigned, typosquatting, exposed credentials, path traversal, or active exploitation seen in the wild. Agents should block or warn by default. |

### URL patterns

`url_patterns` lists every surface an agent might see. Remote servers use
HTTPS URLs with wildcards. Stdio-based servers (npm / PyPI packages
launched by the agent) use a `stdio://package-name` scheme. A server
with both a hosted endpoint and a local package lists both.

## Contributing

Open a PR against [`db.json`](db.json). Each PR should:

- Add one or more entries with a verifiable source (official docs, GitHub
  release, npm / PyPI page).
- Populate `tools` from the server's actual tool manifest &mdash; don't
  guess. If tools vary by configuration, list the default set.
- Set `trust_level` conservatively. `trusted` is reserved for publisher-
  signed first-party servers.
- Update `updated` at the top of the file to today's date.
- Keep `added` at the date the entry first lands.

We prefer additive PRs. Removing a server from the database should be
rare &mdash; most of the time a server should move from `trusted` /
`community` to `suspicious` instead, with a note in the description.

## Known gaps

- The `verified` flag today just means "we've confirmed the server
  exists and exposes the listed tools." It does not imply any ongoing
  verification of publisher keys or release signatures. A stricter
  verification column is future work.
- Stdio-based servers may have a different published name on npm than on
  PyPI; we list the primary distribution channel in `url_patterns`.
- Some servers are distributed as part of larger SaaS products (e.g.
  "Google Workspace MCP" is a family). We collapse closely-related
  servers into a single entry where the tools naturally belong together.

## License

MIT &mdash; see [LICENSE](LICENSE). Entries contributed to this database
are licensed under the same terms; contributors grant an irrevocable
MIT license to their entry text when they open a PR.

## Versioning

The top-level `version` field follows semver. Bumps:

- **Patch** &mdash; added or updated server entries, refined tool lists,
  trust-level changes.
- **Minor** &mdash; new optional schema fields (backward-compatible for
  consumers that ignore unknown fields).
- **Major** &mdash; breaking schema changes. Consumers should pin a
  version or watch for a major bump.
