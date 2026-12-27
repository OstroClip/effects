# OstroClip Effects

OstroClip GPU Video Effects (16-bit float WGSL shader packs: Pro Video FX & Live Cinema Glow)

## Packages (2)

| Name | Slug | Version | Description |
| :--- | :--- | :---: | :--- |
| [**Live Cinema Glow**](com.live.cinemaGlow/) | `com.live.cinemaGlow` | `v1.0.1` | Cross-platform WGSL effect published from OstroClip |
| [**WGSL Pro Video FX (8 Shaders)**](com.ostro.builtin.effects/) | `com.ostro.builtin.effects` | `v2.0.0` | 8 cross-platform 16-bit float WGSL GPU effects: Glow, Blur, Vignette, Film Grain, Chromatic Aberration, Sharpen, Emboss & Pixelate. |

## Build & Publish

All extensions are built and incrementally published from the main monorepo: [**`OstroClip/extensions`**](https://github.com/OstroClip/extensions).

```bash
git clone https://github.com/OstroClip/extensions.git
cd extensions
npm run build && npm run update
```
