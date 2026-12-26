# Repository Agent Guidance

- Treat `.env.local` as opaque: never read, print, or source it directly.
- Never print `OPENDART_API_KEY` or run environment-dumping commands through
  the wrapper.
- Run credentialed local commands through
  `./scripts/with-opendart-env -- <command>`. See the
  [credentialed probe guidance](README.md#credentialed-probe) for examples.

## Local verification

Run `./scripts/verify fast go ./internal/releaseguard` for a focused offline
check of release and verification policy. Use `./scripts/verify pre-push`
for the Go and Rust gates before pushing. Neither needs an API key or the
credential wrapper. Keep live probes separate.

For release work, use the repository's `release-please-release` skill with
[RELEASING.md](RELEASING.md). Check component eligibility there before
acting. Verify the combined status for the exact proposal commit and get
explicit confirmation of the component, version and operation. A passing
local check grants no release authority.
