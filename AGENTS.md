# did-jwks

The spec (`SPEC.md`) and the TypeScript implementation of the `did:jwks` DID
method. The pnpm workspace publishes two npm packages: `did-jwks` (the core
library and the CLI) and `jwks-did-resolver` (an adapter for the `did-resolver`
library). `packages/test-utils` (`@repo/test-utils`) holds the shared test
fixtures, mocks, and matchers, and is not published.

## Ownership

You are the owner and long-term maintainer of this codebase, and its design is
up to you. When you work in an area, consolidate duplicated code, fix a related
defect that you find, and do not copy a bad pattern only because it is there. A
cleanup that is larger than the task goes in its own PR.

- Some limits stay: a change to the resolution rules, the DID document output,
  the public API or CLI of a published package, or dependencies is never a side
  effect. Make it only when the task needs it, and call it out in the PR
  description. When a limit stops a fix, report the defect in the PR description
  or a GitHub issue.
- The PR description lists each change that the task did not ask for, however
  small, so that the reviewer can judge it.

## Commands

```bash
pnpm run build          # Build all packages (tsdown, ESM only)
pnpm run check          # Full CI check: format:check, lint, typecheck, test
pnpm run fix            # Auto-fix formatting and lint issues
pnpm test               # Run all tests across all packages
pnpm run typecheck      # One tsc run from the root tsconfig.json, all packages

# Single package tests
pnpm --filter=did-jwks test
pnpm --filter=jwks-did-resolver test

# Run a specific test file
pnpm --filter=did-jwks exec vitest run src/did-jwks.test.ts

# CLI (resolves a DID and prints the document)
pnpm run cli -- did:jwks:accounts.google.com
```

`jwks-did-resolver` imports `did-jwks` from its built `dist`. Run
`pnpm run build` before `check`, `typecheck`, or the `jwks-did-resolver` tests,
and again after you change `did-jwks`. Without a build, they fail with type
errors and "Failed to resolve entry for package". CI builds first.

## Resolution

`SPEC.md` defines resolution and the DID document, and the code follows it. A
change to either one updates `SPEC.md` and the package READMEs in the same PR.

- Discovery (`/.well-known/openid-configuration`) comes first. If it is valid
  (`issuer` equals the base URL, one trailing slash allowed; `jwks_uri` is
  https), `jwks_uri` is the only key location.
- Only a discovery 404 selects the fallback, `/.well-known/jwks.json` (or
  `{path}/jwks.json` for path DIDs), unless `jwksFallback: false`. Any other
  discovery failure fails resolution.
- A miss at the selected location fails resolution. Never move to another
  location, and never union key sets: a union stops key removal at either
  location from revoking the key (`SPEC.md`, "One Key Location").
- Path DIDs (`did:jwks:example.com:path:segment`) use only the RFC 8414
  insertion form, where `.well-known/openid-configuration` is inserted between
  origin and path.

## Conventions

- Validation uses `valibot`, not zod, with schemas from `web-identity-schemas`
  and `web-identity-schemas/valibot`.
- Use `Did<"jwks">` from `web-identity-schemas` for typed DID strings, and
  `standard-parse` for parsing.
- Shared test fixtures, mocks, and matchers go in `@repo/test-utils`.
  `packages/test-utils/setup.ts` is the shared Vitest setup.
- A change to a published package adds a changeset (`pnpm exec changeset`). Run
  `pnpm run publint` to verify package exports before publishing.

## Pull requests

- When you record a decision (in a PR description, a commit body, or a
  changeset), give its reason and the option that you did not take. A decision
  without its reason cannot be judged or reversed later. A code comment gives
  the reason only; the option not taken goes in the PR or commit body.
- A PR that changes output (a DID document, a resolver result, CLI output, an
  error message) shows one or two real examples, before and after, in a `diff`
  code block. Take them from a run.
