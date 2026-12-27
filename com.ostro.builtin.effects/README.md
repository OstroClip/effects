# WGSL Pro Video FX (8 Shaders)

8 cross-platform 16-bit float WGSL GPU effects: Glow, Blur, Vignette, Film Grain, Chromatic Aberration, Sharpen, Emboss & Pixelate.

| Field | Value |
| :--- | :--- |
| **ID / Slug** | `com.ostro.builtin.effects` |
| **Type** | `effects` (`effect`) |
| **Version** | `2.0.0` |
| **Category** | `effects` |
| **Publisher** | Ostro Official |
| **Tier** | Tier 1 · WGSL Shader Pack |
| **Platforms** | macos, windows, linux |
| **Signature** | `Ed25519+SHA-256` |

## Permissions

- `render:pass`
- `gpu:shader`
- `ui:slot`
- `timeline:write`

## Package Contents

- `manifest.json`
- `README.md`
- `ostroext.json`
- `shaders/main.wgsl`
- `shaders/fx-glow.wgsl`
- `shaders/fx-blur.wgsl`
- `shaders/fx-vignette.wgsl`
- `shaders/fx-film-grain.wgsl`
- `shaders/fx-chromatic-aberration.wgsl`
- `shaders/fx-sharpen.wgsl`
- `shaders/fx-emboss.wgsl`
- `shaders/fx-pixelate.wgsl`

## Install in OstroClip

Deep link:

```text
ostroclip://install?type=effects&slug=com.ostro.builtin.effects
```

Or fetch directly from the local Studio Store registry:

```bash
curl -s http://127.0.0.1:4110/api/registry/effects/com.ostro.builtin.effects | jq .
```

## Republish

```bash
node scripts/publish-all-extensions.mjs effects/com.ostro.builtin.effects
```
