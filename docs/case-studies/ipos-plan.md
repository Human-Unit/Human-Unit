# IPOS.Plan — Local-first editorial workspace

**Next.js · TypeScript · IndexedDB · MCP**

A planning workspace for media production: briefs, assignments, deadlines, document editing, version history and publication.

## Architecture

```mermaid
flowchart LR
 A[Dashboard and editor] --> B[Plan repository]
 B --> C[(IndexedDB)]
 B --> D[Backup and document export]
 B --> E[Explicit publication]
 E --> F[Published snapshots]
 B -. Optional explicit sync .-> G[Private workspace]
 H[MCP client] -. Authorized access .-> G
```

## Engineering decisions

- Keep ordinary editing local-first and separate publication from private synchronization.
- Use a versioned portable document schema and explicit backup/export.
- Separate owner authorization from optional AI integration permissions.
- Use version checks for remote writes to reduce lost updates.
- Test the built application with browser automation in addition to unit checks.

## Verification and scope

The repository documents lint, type checking, unit tests, MCP preflight checks, production build and Playwright checks in CI. Mocked integrations do not establish real OAuth or storage connectivity. The documented MCP integration requires separate configuration and end-to-end acceptance; this is not a claim of a fully operational multi-user cloud service.

No fresh CI run or performance benchmark was executed for this public case study.
