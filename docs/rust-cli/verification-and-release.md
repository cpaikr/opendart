# Rust CLI verification and release

## Source-package gate

Before registry publication, the supported distribution is the reviewed source
checkout at
`sdk/rust/crates/opendart-cli`. Its manifest exact-pins the local `opendart`
dependency and the workspace `serde_json` behavior, includes its own lockfile,
and allows publication only to crates.io.

Credential-free verification checks the exact package inventory, packages the
SDK and CLI workspace together, and installs the CLI from source with
`--locked --offline`. Linux and Windows runners execute both
`opendart --version` and keyless `opendart operations list` from a clean install
root. A local POSIX equivalent is:

```sh
cargo +1.97.1 fetch --locked --manifest-path sdk/rust/Cargo.toml
install_workspace="$(mktemp -d)"
CARGO_TARGET_DIR="${install_workspace}/target" \
  cargo +1.97.1 install --locked --offline \
  --path sdk/rust/crates/opendart-cli --root "${install_workspace}/root"
"${install_workspace}/root/bin/opendart" --version
"${install_workspace}/root/bin/opendart" operations list
```

### Check macOS locally

CI does not run macOS, but macOS has its own artifact publication code and stays
in the [support matrix](public-contract.md). On a Mac, run these tests and the
clean install above before a CLI release and after changing
`sdk/rust/crates/opendart-cli/src/artifact`:

```sh
RUSTFLAGS="--cfg opendart_compat" cargo +1.97.1 test --locked --offline \
  --manifest-path sdk/rust/Cargo.toml -p opendart-cli --bin opendart
RUSTFLAGS="--cfg opendart_compat" cargo +1.97.1 test --locked --offline \
  --manifest-path sdk/rust/Cargo.toml -p opendart-cli --test binary_loopback
```

Moving the SDK or JSON encoder pin requires explicit CLI compatibility review.
The SDK Release Please component updates the CLI's exact local dependency pin,
but that dependency-only update does not change the CLI version or changelog.

## Credentialed developer checks

The repository-local `scripts/with-opendart-env` wrapper validates the ignored
`.env.local` file and injects `OPENDART_API_KEY` only into its child process. It
uses `exec`, so the CLI's exit status and standard streams remain unchanged.
This wrapper is developer tooling and does not add dotenv loading to the public
CLI contract.

## Independent release ownership

Release Please has an independent `sdk/rust/crates/opendart-cli` component. It
owns the CLI Cargo version, changelog, `opendart-cli-vX.Y.Z` tag identity, and
matching workspace-lock entry. CLI-only changes do not belong to the root
specification or `opendart` SDK components.

`.release-please-manifest.json` already contains the SDK component; that does
not open the CLI path. Until the
[CLI plan](../../plans/rust/public-opendart-cli.md) deliberately opens it, the
CLI manifest entry remains absent. The configured CLI component excludes its
package path from proposal eligibility, and the guard rejects any CLI manifest
entry or release output.

The CLI publication gate is stricter than Cargo's dependency syntax. A
prerelease `opendart` artifact does not satisfy it. Before the CLI
release-manifest entry, proposal eligibility, or authority-bearing publication
job is enabled:

- an exact non-prerelease `opendart` registry version must be published and
  fully verified by the SDK source-package pipeline;
- the SDK's trusted-publishing path, component isolation, and interrupted-run
  recovery must have succeeded for that non-prerelease version; and
- `sdk/rust/crates/opendart-cli/Cargo.toml` must exact-pin that verified
  immutable version.

Release Please keeps SDK and CLI approval separate from each other and from a
specification release. The CLI path may reuse the proven crate-release workflow,
but it must not share component outputs, package evidence, environments, or
credentials.

## Prepared artifact comparison

`opendart-tool verify-crate-artifact` is the local post-publication
verification seam. It never downloads, queries, or publishes a package. Its
caller must supply distinct local candidate and accepted `.crate` files, the
accepted registry checksum, exact package metadata and revision, and the
reviewed inventory.

The verifier checks the accepted checksum, safe bounded gzip/tar structure,
zero padding and tails, full expanded tar identity, exact files and contents,
both Cargo manifests, and clean Cargo VCS metadata. Reports and failures omit
local paths and file contents. The publication workflow must acquire the
accepted artifact and checksum through separately authorized registry logic
before invoking this command.

## Publication and interrupted-release recovery

After the non-prerelease SDK gate is satisfied, add the CLI path to the proven
automated pipeline and recover conservatively:

1. Consume only the exact
   `sdk/rust/crates/opendart-cli--release_created`, `--tag_name`, `--version`,
   and `--sha` outputs, or an exactly matching interrupted
   `opendart-cli-vX.Y.Z` draft detected before Release Please runs. Require its
   target to be a full immutable candidate SHA that is an ancestor of current
   `main`; keep that candidate fixed if a newer workflow repair resumes it.
2. Confirm that the CLI's exact SDK dependency equals the already verified
   non-prerelease registry version. Reproduce the CLI source package, lockfile,
   and reviewed inventory without credentials; run locked package and publish
   dry-runs before entering an authority-bearing job.
3. Enter only the `crates-io-opendart-cli` environment and recheck name, owner,
   and exact-version state immediately before publication. A name conflict or
   unexpected owner stops for a product decision.
4. If the version is absent, publish once with
   `cargo +1.97.1 publish --locked --no-verify` at the exact candidate SHA. The
   credential-free dry-run already performed the build, so `--no-verify` keeps
   registry authority out of dependency and build scripts. If Cargo times out
   or the version is already present after interruption, reconcile instead of
   republishing.
5. Download the accepted crate and registry checksum, run the prepared local
   verifier, and require exact checksum, manifests, contents, inventory, and VCS
   provenance. Then install the exact registry version with `--locked` in clean
   Linux, macOS, and Windows roots, run keyless discovery, and wait for docs.rs.
6. Give the finalizer GitHub contents-write authority but no crates.io
   credential. Finalize only the matching component draft after every immutable
   registry check passes and its beta/stable prerelease flag matches the
   proposal. Explicitly keep `latest=false`; repository-global Latest belongs
   to the independent specification convention. A mismatch leaves the draft
   unpublished; tags, assets, and registry versions are never moved or replaced.

## First-release bootstrap

The first `opendart-cli` version follows the same beta-to-stable bootstrap as the
SDK. Temporarily configure `versioning: prerelease`, `prerelease: true`,
`prerelease-type: beta`, and package-scoped `release-as: 0.1.0-beta.1`, then
publish the reviewed beta with a short-lived API token capable of creating the
new crate in its protected component environment. After public verification,
revoke the token, configure the trusted publisher for the exact
repository/workflow/environment, and replace the token path with commit-pinned
OIDC authentication. Keep prerelease versioning, set `prerelease: false`, and
update `release-as` to `0.1.0` for the explicitly reviewed stable promotion.
That delivery also needs a release-eligible Conventional Commit under
`sdk/rust/crates/opendart-cli` recording the verified beta and stable support
contract; out-of-path configuration alone does not make the component eligible
for a Release Please proposal, and an empty bump commit is not acceptable.
After stable succeeds, remove `release-as` and the three temporary prerelease
fields. Do not retain a token fallback; Release Please PR review and merge
remains the only routine human gate after bootstrap.

## Release boundaries

A real OpenDART smoke call is optional post-release evidence, not a publication
or finalization gate. Run it only through the separately authorized protected
live path after the release succeeds. The crate pipeline never receives
`OPENDART_API_KEY`, and volatile upstream service health cannot block or roll
back an otherwise verified immutable release.

Prebuilt binaries, installers, and package-manager releases remain outside this
source-distribution flow and belong to the
[prebuilt-release task](../../tasks/rust/opendart-cli-prebuilt-releases.md).
