# tibber-aws

`@tibber/tibber-aws`, the TypeScript wrapper around AWS SDK v3 that Tibber's Node services import for SNS topics, SQS
queues and their listeners, S3, Secrets Manager, Lambda and RDS IAM tokens. Published to GitHub Packages. Org-wide
conventions come from the plugins enabled in `.claude/settings.json`.

**This repository is public.** Keep internal hostnames, internal service and repository names, ticket ids and
internal process (deploy tooling, chat channels) out of code, docs, ADRs, commit messages and pull request bodies.

## Layout

| Path | What it is |
|---|---|
| `src/index.ts` | The public API; anything not exported here is internal |
| `src/queue/` | `Topic`, `Queue`, `QueueSubjectListener` (subject routing, retries) and `snsMessage.ts` (the gzip/brotli message format, shared with Tibber's .NET services: change it on both sides) |
| `src/s3/`, `src/secrets/`, `src/lambda/`, `src/rds/` | One folder per AWS service. `secrets/syncSecrets.ts` is loaded by path through `sync-rpc` (`getSecretCollection.ts`): renaming or moving it breaks only at runtime |
| `test/` | Jest tests against AWS emulated by Floci. Jest runs the compiled `dist/test/*test.js`: a test in a subfolder never runs, and a deleted test keeps running until `yarn clean` |
| `doc/adr/` | Architecture Decision Records, numbered `NNNN-title.md` |

## Commands

```sh
yarn install
docker compose -f docker-compose-test.yml up -d # Floci on :4566; the tests need it answering
for i in $(seq 30); do curl -s -o /dev/null localhost:4566 && break; sleep 1; done   # healthcheck can say unhealthy while it serves
yarn test                                       # compiles first, then jest, then `gts lint`
yarn fix                                        # gts autofix
docker compose -f docker-compose-test.yml down
```

## Conventions

- **ADR before architecture.** A breaking change to the public API, a wrapper for a new AWS service or a change to the queue message format needs an ADR in `doc/adr/`, committed in the same PR as the code.
- **The squash title decides the release.** Merging to `master` runs semantic-release: `fix:` publishes a patch, `feat:` a minor, a `BREAKING CHANGE:` footer in the squash body a major, and `chore:`, `docs:`, `refactor:` or `feat!:` (the `!` is not parsed) publish nothing. Title the PR as the change deserves; the readme's "Releases & publishing" section covers dependency bumps and a failed publish.
- Versions live in git tags and GitHub releases. `package.json`'s version and `CHANGELOG.md` stay frozen at 7.0.23; leave them alone.
