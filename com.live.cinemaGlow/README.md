# Live Cinema Glow

Cross-platform WGSL effect published from OstroClip

| Field | Value |
| :--- | :--- |
| **ID / Slug** | `com.live.cinemaGlow` |
| **Type** | `effects` (`effect`) |
| **Version** | `1.0.0` |
| **Category** | `effects` |
| **Publisher** | Community Creator |
| **Tier** | Tier 2 · Community Extension |
| **Platforms** | macos, windows, linux |
| **Signature** | `Ed25519+SHA-256` |

## Permissions

- `ui:slot`
- `ui:toast`
- `ext:ostro`

## Package Contents

- `manifest.json`
- `README.md`
- `ostroext.json`
- `shaders/com.live.cinemaGlow.wgsl`

## Install in OstroClip

Deep link:

```text
ostroclip://install?type=effects&slug=com.live.cinemaGlow
```

Or fetch directly from the local Studio Store registry:

```bash
curl -s http://127.0.0.1:4110/api/registry/effects/com.live.cinemaGlow | jq .
```

## Republish

```bash
node scripts/publish-all-extensions.mjs effects/com.live.cinemaGlow
```

## Changelog

- v1.0.1: Verified standalone build & incremental Marketplace Publish API update pipeline.
