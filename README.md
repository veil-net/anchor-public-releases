# anchor-public-releases

Public distribution of garbled, genesis-pinned `anchord` and lockdown `anchorctl` binaries,
`manifest.json`, and the public `proto/anchor/v1/` gRPC schemas.

## Contents

- `proto/anchor/v1/` — gRPC / protobuf schemas for `anchord`
- `release.json` — metadata for the current branch (`channel`, `stamp`, `anchor`, `pin`)
- GitHub Releases — garbled `anchord` and lockdown `anchorctl` binaries, `manifest.json`, and `proto.tar.gz`

## Channels

| Channel | Branch | Tag |
| --- | --- | --- |
| Production | `main` | `YYYYMMDD-HHMMSS` (permanent) and `latest` |
| Dev | `dev` | `dev-latest` (pre-release) |

This repository is updated automatically by the release pipeline. Do not commit manually.
