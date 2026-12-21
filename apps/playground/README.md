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
remote default and do not commit font files to the repository.

## Quick start highlighting

The install command and React example use
[Geist Mono Highlight](https://geist-mono-highlight.vercel.app/).
`QuickStart.css` loads the
[WOFF2](https://geist-mono-highlight.vercel.app/GeistMonoHighlight.woff2)
directly from the project site and uses the built-in One Dark theme with
the dark palette. Both snippets use system monospace if the font is unavailable.

## Requirements

- Node.js 24 and pnpm 11.
- Rust 1.85 through `rustup`.
