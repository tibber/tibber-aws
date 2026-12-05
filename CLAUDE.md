# tibber-aws

`@tibber/tibber-aws`, the TypeScript wrapper around AWS SDK v3 that Tibber's Node services import for SNS topics, SQS
queues and their listeners, S3, Secrets Manager, Lambda and RDS IAM tokens. Published to GitHub Packages. Org-wide
conventions come from the `fa-platform-plugin` skills enabled in `.claude/settings.json`; start with
`engineering-conventions`.

## Layout

| Path | What it is |
|---|---|
| `src/index.ts` | The public API: consumers can import only what is exported here |
| `src/queue/` | `Topic`, `Queue`, `QueueSubjectListener` (subject routing, retries) and `snsMessage.ts` (the gzip/brotli message format shared with Tibber.Services.Utilities) |
| `src/s3/`, `src/secrets/`, `src/lambda/`, `src/rds/` | One folder per AWS service |
| `test/` | Jest tests against AWS emulated by Floci; jest runs the compiled `dist/test/*test.js`, not the `.ts` files |
| `doc/adr/` | Architecture Decision Records, numbered `NNNN-title.md` |

## Commands

```sh
yarn install                                    # needs a GitHub Packages read token in ~/.npmrc
docker compose -f docker-compose-test.yml up -d # Floci on :4566; the tests need it running
yarn test                                       # compiles first, then jest, then `gts lint`
yarn fix                                        # gts autofix
docker compose -f docker-compose-test.yml down
```

## Conventions

- **ADR before architecture.** A breaking change to the public API, a wrapper for a new AWS service or a change to the queue message format needs an ADR in `doc/adr/`, committed in the same PR as the code.
- **The squash title decides the release.** Merging to `master` runs semantic-release: `fix:` publishes a patch, `feat:` a minor, `feat!:` or a `BREAKING CHANGE:` footer a major, and `chore:`, `docs:` or `refactor:` publish nothing. Title the PR as the change deserves; the readme's "Releases & publishing" section covers dependency bumps and a failed publish.
- Versions live in git tags and GitHub releases. `package.json`'s version and `CHANGELOG.md` stay frozen at 7.0.23; leave them alone.
