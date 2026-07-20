# tailwind-lite

A standalone Tailwind CSS v4.3 compiler written in Rust. Produces a single binary with no runtime dependencies. No Node.js, no npm, no `node_modules` required. This is an extremely minimal fully native build for constrained environments (<5mb compared to standard ~130mb). It does not resolve any imports from node modules, it does not support plugins and there may be bugs around edge cases. This project was mostly developed by Claude with extensive guidance (it had a pretty hard time). This is not intended to be used in HMR during development.

## Project status: finished

This project is complete and will not receive further updates. It was built for exactly one purpose — compiling Tailwind CSS in a locked-down work development environment that cannot tolerate the standard ~130mb Node toolchain — and it does that job. It is not a general-purpose replacement for the official CLI and is not maintained as one.

There is deliberately no test suite or CI in this repo. Correctness was validated by differential testing: diffing this compiler's output against the official Tailwind CSS v4.3.0 CLI across several real-world fixture projects (including a full shadcn/ui project and a stress-test fixture) until the outputs matched. The known remaining deviations are listed below.

### Known deviations from the official CLI

The output matches the official v4.3.0 CLI closely (~99% on real projects), but is not byte-for-byte identical. Known gaps:

- Named group/peer modifiers are dropped: `group-hover/sidebar:underline` produces no output.
- The font-size line-height shorthand modifier is ignored: `text-sm/6` keeps the font's default line-height instead of `calc(var(--spacing) * 6)`.
- Underscores inside arbitrary `url()` values are decoded to spaces: `bg-[url(/img_1.png)]` emits `url(/img 1.png)`.
- Math operators in arbitrary values aren't fully space-normalized: `w-[calc(100%/3)]` emits `calc(100%/3)` where the official CLI emits `calc(100% / 3)`.
- A handful of `@property` declarations and base reset variables for `text-shadow` utilities are missing.

None of these mattered for the environment this was built for. If you need them, the official CLI is the answer.

## Install

Download a prebuilt binary from the [Releases](../../releases) page for your platform:

- `tailwind-lite-macos-aarch64` (Apple Silicon)
- `tailwind-lite-macos-x86_64` (Intel Mac)
- `tailwind-lite-linux-x86_64`
- `tailwind-lite-linux-aarch64`
- `tailwind-lite-windows-x86_64.exe`

## Build from source

```sh
cargo build --release
# Binary is at target/release/tailwind-lite
```

## Usage

```sh
tailwind-lite --input src/input.css --output dist/output.css
```

### Options

| Flag                  | Description                                    |
| --------------------- | ---------------------------------------------- |
| `-i, --input <FILE>`  | Path to your input CSS file                    |
| `-o, --output <FILE>` | Output file path (prints to stdout if omitted) |
| `--cwd <DIR>`         | Working directory for source scanning          |
| `--minify`            | Minify the output CSS                          |

### Input CSS

Your input CSS should work exactly like it does with the official Tailwind CLI:

```css
@import 'tailwindcss';

@theme {
  --color-primary: oklch(0.65 0.15 340);
}
```

You can use `@import` to pull in local CSS files:

```css
@import 'tailwindcss';
@import './custom.css';
```

Bare package imports (like `@import "tw-animate"`) are not supported since there is no Node module resolution. To use CSS from npm packages, copy the CSS file into your project and import it by path instead.

## What is supported

- `@import "tailwindcss"` (theme, preflight, and utilities are all embedded in the binary)
- `@theme` and `@theme inline` declarations
- `@layer base`, `@layer utilities`, `@layer components`
- `@apply` with full property-order sorting
- `@utility` (custom utilities)
- `@custom-variant`
- `@keyframes`
- `@source` directives
- All built-in utilities and variants from Tailwind CSS v4.3
- Automatic source scanning (HTML, JSX, TSX, Vue, Svelte, PHP, and more)
- Minification via `--minify`

## What is not supported

- Watch mode / file watching
- Bare package imports (`@import "some-package"`)
- `@plugin` directives
- PostCSS plugin mode

## How it works

The theme defaults and preflight CSS are compiled into the binary at build time. The class extractor comes from the official `tailwindcss-oxide` crate (the same Rust-based scanner that the real Tailwind CLI uses). Everything else is a direct port of the TypeScript compilation pipeline.

## License

MIT
