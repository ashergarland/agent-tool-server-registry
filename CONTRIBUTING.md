# Source catalog contribution and validation contract

This is the contribution reference for the source discovery catalog. It
describes the behavior at revision `6fa7d51c1b4186688255905ac7ad3f08c0f377fa`,
`schemaVersion` 1. The repository maintainers own membership, lifecycle
decisions, and this contract. The
[Platform DDD pilot at its reviewed revision](https://github.com/ashergarland/agent-tool-platform/blob/2f49714c158fc846895ea4081b7e2891c3c6b5e0/docs/documentation-driven-development.md)
is advisory guidance under review, not a released dependency.

Contract lifecycle (`unassigned`, `proposed`, `supported`, `deprecated`,
`retired`) is separate from evidence (`verified`, `partial`, `missing`) and from
the **server** lifecycle values in the [README](README.md#entry-shape). The
observations below are `unassigned`: implementation, documentation, and checks
alone do not establish owner approval. Only maintainers can approve contract
status changes. Never reuse an ID for a different rule; retain a replaced rule
and its status, assign a new ID, and link both.

## Coverage map

| ID            | Public behavior                            | Lifecycle  | Evidence | Open decision or gap                                                    |
| ------------- | ------------------------------------------ | ---------- | -------- | ----------------------------------------------------------------------- |
| CAT-SCOPE-001 | Discovery scope and membership             | unassigned | partial  | Maintainer approval and repository membership are not verified offline. |
| CAT-ENTRY-001 | Entry shape and server lifecycle           | unassigned | partial  | Lifecycle accuracy and category ordering require review.                |
| CAT-VALID-001 | Offline validation, failures, and recovery | unassigned | partial  | No dedicated automated positive or negative validator tests exist.      |

These are observations at the revision above, not new membership or lifecycle
decisions. Evidence links and examples follow each rule.

## CAT-SCOPE-001: Discovery and boundaries

All catalog changes are reviewed pull requests to this repository. Edit
[`catalog.json`](catalog.json) by hand; nothing here is generated.

Only broad discovery and lifecycle information: an ID, display name, short
summary, repository URL, lifecycle, and categories.

Everything else — tools, configuration, secrets, authentication, MCP and OpenAPI
interfaces, infrastructure, packages, images, security controls, and releases —
belongs in the server repository and must not be duplicated here.

The source catalog is not the versioned Platform Registry, a deployment or
readiness record, or a publication mechanism. Listing a repository does not
publish, deploy, certify, or test a server; see the
[README scope](README.md#what-this-repository-is). The owning server repository
remains authoritative for its details. Maintainers decide membership based on
repository evidence; the template and this registry are excluded.

**Examples:** A broad summary of an eligible source repository belongs here;
credentials or a deployment configuration do not. An accepted edit changes
discovery data only, not server or deployment state. Evidence:
[README](README.md#what-this-repository-is), [catalog](catalog.json), and
[schema](schema/catalog.schema.json). There is no automated membership or online
existence check. If eligibility or authority is unclear, ask the maintainers
before proposing an entry.

## CAT-ENTRY-001: Shape and server lifecycle

The [schema](schema/catalog.schema.json) is authoritative for machine-readable
shape and limits. It requires `$schema`, `schemaVersion: 1`, and `servers`, and
rejects extra properties. Each server requires `id`, `name`, `summary`,
`repository`, `lifecycle`, and `categories`. The schema permits a summary of up
to 200 characters; contribution guidance asks for under 200. The schema requires
nonempty, unique categories; sorted categories are a review rule, not an
automated check. The [README](README.md#entry-shape) defines server lifecycle
values. Maintainers decide the conservative accurate value from current source,
not intent or old metadata.

For `deprecated`, a `deprecation` object with a reason is required and a
replacement ID is optional. No other lifecycle may have that object. The schema
checks the replacement's format, not whether it exists. Deprecated entries stay
discoverable; `archived` denotes historical, unmaintained repositories that are
not superseded.

The following complete standalone catalog uses the existing
[Azure entry](catalog.json). It is valid against the current schema and
validator; it is an example, not a membership change:

```json
{
  "$schema": "./schema/catalog.schema.json",
  "schemaVersion": 1,
  "servers": [
    {
      "id": "agent-tool-server-azure",
      "name": "Azure Agent Tool Server",
      "summary": "Provides constrained tools for inspecting, diagnosing, and operating Azure cloud resources.",
      "repository": "https://github.com/ashergarland/agent-tool-server-azure",
      "lifecycle": "development",
      "categories": ["cloud-operations", "developer-tools", "infrastructure"]
    }
  ]
}
```

By contrast, a legacy metadata wrapper is not a server entry:

```json
{ "serverMetadata": { "name": "Azure Agent Tool Server" } }
```

Pasting this object into `servers` fails: `serverMetadata` is an additional
property and the required server fields are missing. Do not copy per-server
metadata into the catalog; construct a catalog entry from current source
evidence and request maintainer review. Evidence:
[schema](schema/catalog.schema.json) and [validator](scripts/validate.mjs);
there are no dedicated entry-shape tests.

## Manual contribution workflow

1. Confirm the repository is an `ashergarland/agent-tool-server-*` repository.
2. Edit `catalog.json` by hand. Add or update an object in `servers` with:
   - `id`: the repository name, lowercase kebab-case;
   - `name`: a short display name;
   - `summary`: a factual description of the project's broad purpose, under 200
     characters;
   - `repository`: `https://github.com/ashergarland/<id>`;
   - `lifecycle`: the most conservative accurate value; and
   - `categories`: a nonempty, unique, alphabetically sorted list of lowercase
     kebab-case tags.
3. Keep `servers` sorted by `id`; IDs and repository URLs must be unique.
4. For deprecation, follow
   [CAT-ENTRY-001](#cat-entry-001-shape-and-server-lifecycle).
5. Run the [offline checks](#cat-valid-001-offline-validation-and-recovery) and
   open a reviewed PR with repository evidence. Membership and lifecycle
   decisions remain with maintainers.

Base the lifecycle and summary on the repository's current contents, not on
intent or older metadata.

## CAT-VALID-001: Offline validation and recovery

Prerequisites: Node.js 22 or newer and installed dependencies (`npm ci`). After
dependencies are installed, validation itself is offline: it reads the local
catalog and schema and does not contact GitHub or servers.

```bash
npm ci
npm run validate
npm run verify
```

[`package.json`](package.json) also defines `npm run format` (writes formatting)
and `npm run format:check` (checks it). `npm run verify` runs format checking
followed by validation. The [validator](scripts/validate.mjs) parses JSON,
checks the schema, then checks unique IDs and repository URLs, server ID
ordering, and exact `https://github.com/ashergarland/<id>` matching. Success
prints the server count and exits successfully; invalid JSON, schema violations,
or catalog rule violations fail with diagnostics and a nonzero exit. These
checks do not change the catalog, publish anything, check category order, or
verify repository existence, ownership, lifecycle accuracy, or readiness online.

**Examples:** The standalone catalog above passes. Two identical entries fail
the duplicate ID and URL checks; a repository URL that names a different ID
fails exact matching. Correct the reported JSON, schema, ordering, uniqueness,
or URL problem and rerun `npm run verify`; resolve disputed membership or
lifecycle with maintainers instead of guessing. Formatting failures can be
corrected with `npm run format` and reviewed before rerunning verification.
Evidence is the [schema](schema/catalog.schema.json),
[validator](scripts/validate.mjs), and [scripts](package.json); dedicated
automated negative and recovery tests are a gap.

## Review standards

Reviewers verify repository ownership and naming, unique IDs and repository
URLs, sorted entries and categories, conservative and accurate lifecycle values,
factual summaries, the absence of duplicated per-server metadata, and that all
local checks pass.
