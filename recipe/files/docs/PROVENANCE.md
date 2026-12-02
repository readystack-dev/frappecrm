# Provenance — Frappe CRM (`v1.90.0-CE-ubuntu24.04-r8`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/frappe/crm
- Revision built: `v1.90.0` (commit `36bd8859f2a6345a620477bc708d0546e8c3f08a`)
- Source tree: `bf0aa1f01cdb2aad41ae55d77ead24f1399f77b93c61cdc99c0baf7c48d8ceca` over 1111 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-python`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796191712` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/frappecrm:v1.90.0-CE-ubuntu24.04-r8` — index digest `sha256:6d1a465905603f9ffac11844a6f9bb336fe483158e447f219961204eaa503680` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:e6df969a431b4847683a945bf13168d2f49c584cd4cf1257ffdceedbc082fe74` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/frappecrm:v1.90.0-CE-ubuntu24.04-r8`

## Pinned inputs, and why

- 17 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 1, image digests 1, language runtimes and toolchains 2, files the vendor stage downloads 1, pins in the kit's dockerfiles 4, readystack's build engine 1, dependencies upstream chose 2, services the release checks run beside 3).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-frappecrm-v1.90.0-CE-ubuntu24.04-r8.trail.json`, published beside this archive and signed with the release key (`ReadyStack-frappecrm-v1.90.0-CE-ubuntu24.04-r8.trail.json.sigstore`), and readable at https://readystack.dev/products/frappecrm/trail/v1.90.0-CE-ubuntu24.04-r8.

