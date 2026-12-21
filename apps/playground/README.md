# Yuragi Playground

The playground contains Yuragi's interactive demo, shard inspector, and
experimental WASM lab. Its landing title is rendered by Yuragi itself using a
precompiled static outline, so the first visual does not wait for the runtime
font or WASM compiler.

## Run locally

From the repository root:

```bash
pnpm install
pnpm dev
```

Create a production build with:

```bash
pnpm playground:build
```

Both commands build `@yuragi-labs/core` before Vite starts, including the Rust
WASM module. The generated module is written to
`packages/core/wasm/yuragi_wasm_compiler.wasm`, then copied into core's dist
output for production bundling.

## Hero outline

The committed `src/hero/hero-outline.json` asset is generated from the pinned
Source Han Serif font through `@yuragi-labs/compiler` and rendered through
`@yuragi-labs/react/static`.

Regenerate it after changing the font or outline compiler:

```bash
pnpm build
pnpm --filter @yuragi-labs/playground hero:generate
```

Keeping this small outline in the repository makes the landing title available
immediately and keeps production builds independent of the font download.
Hero generation ignores `YURAGI_FONT` and verifies the pinned font checksum so
local playground overrides cannot change the committed baseline.

## Playground font

The default title font is `SourceHanSerifSC-VF.otf` at `wght: 900`, matching
the font used by Layered. During local development it is downloaded on first
run and cached under the repository-root `node_modules/.cache/yuragi/fonts`.

Use a local font instead:

```bash
YURAGI_FONT="/path/to/title-font.otf" pnpm dev
```

`YURAGI_FONT` also accepts an `http:` or `https:` URL. Remote fonts are
downloaded into the same shared cache. Production builds use the configured
remote default for the title font.

## Quick start highlighting

The install command and React example share
[Geist Mono Highlight](https://geist-mono-highlight.vercel.app/).
The browser loads the font when either snippet first enters the viewport.
`QuickStart.css` applies Yuragi's colors to the One Dark theme.

The playground serves the standard WOFF2 alongside the
[font license](public/fonts/geist-mono-highlight/OFL.txt) and
[model license](public/fonts/geist-mono-highlight/LICENSE-gpu-lexer.txt).

## Requirements

- Node.js 24 and pnpm 11.
- Rust 1.85 through `rustup`.
