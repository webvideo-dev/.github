# WebVideo

**An open, browser-native format for interactive video (Apache-2.0).**

WebVideo replaces flat, pixel-baked MP4s with a declarative JSON timeline (`webvideo.json`) that composes live HTML, WebGL, SVG, images, video clips, spatial Web Audio, multi-track captions, vector camera moves, attention effects, chapters, cuts, and stage interactions on a single deterministic master clock.

## Start here

- **Website & live examples:** [webvideo.dev](https://webvideo.dev/)
- **Format specification, schema, player & CLI:** [webvideo-dev/webvideo](https://github.com/webvideo-dev/webvideo)
- **Reference player:** [`@webvideo/player`](https://www.npmjs.com/package/@webvideo/player) — zero-dependency browser runtime & `<webvideo-player>` custom element
- **Local CLI & hot-reload launcher:** [`@webvideo/play`](https://www.npmjs.com/package/@webvideo/play) — preview any local directory or remote URL (`npx @webvideo/play ./my-video --watch`)
- **JSON Schema (v1):** [`webvideo.v1.json`](https://webvideo.dev/schemas/webvideo.v1.json)

## Why WebVideo

- **Display-resolution crispness:** UI, diagrams, code, and 3D/WebGL views render live at native DPI instead of softening on Retina/4K displays.
- **Interactive by design:** Built-in `cta`, `hotspot`, and branching `choice` interactions, named `cuts[]`, localized manifests (`locales[]`), and a clock-synced Companion panel (word-synced transcript, chapters, copyable code snippets, links).
- **Static hosting, zero lock-in:** A WebVideo bundle is a plain folder served over HTTP/HTTPS — no transcoding pipeline or proprietary hosting required.

## Get involved

- Browse the [WebVideo 1.0 specification](https://github.com/webvideo-dev/webvideo/blob/main/SPEC.md) and [live reference examples](https://webvideo.dev/examples).
- Report issues or propose format improvements in [webvideo-dev/webvideo](https://github.com/webvideo-dev/webvideo/issues).
- Reach out at [webvideo.dev/contact](https://webvideo.dev/contact).
