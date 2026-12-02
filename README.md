# Potrace

Trace raster images into SVG outlines with a JavaScript port of Potrace JS for Node.js.

[![CI/Test](https://github.com/oslllo/potrace/actions/workflows/ci.test.yml/badge.svg)](https://github.com/oslllo/potrace/actions/workflows/ci.test.yml)
[![npm](https://img.shields.io/npm/v/oslllo-potrace)](https://www.npmjs.com/package/oslllo-potrace)

| Original image | Traced output |
| --- | --- |
| ![Original tree](example/tree.jpg) | ![Traced tree](example/tree.png) |

The project aims to match the output of the original Potrace JS port. It reads an image with Jimp, converts its pixels to a binary bitmap, finds outlines, and generates SVG path data.

## Contents

- [Installation](#installation)
- [Quick start](#quick-start)
- [Input and output](#input-and-output)
- [Tracing options](#tracing-options)
- [Rendering a preview](#rendering-a-preview)
- [Development](#development)
- [Changelog and license](#changelog-and-license)

## Installation

**Requires Node.js 22.12 or later.** The package uses Jimp 1.7 with patched image detection and validation dependencies. CI tests Node.js 22 and 24 on Linux, macOS, and Windows.

```sh
npm install oslllo-potrace
# Or:
yarn add oslllo-potrace
```

This README describes the current source on `master`. Check the release's requirements when using an older package version.

## Quick start

```js
const fs = require("node:fs/promises");
const Potrace = require("oslllo-potrace");

async function main() {
  const svg = await Potrace("image.png").trace();
  await fs.writeFile("traced.svg", svg);
  console.log("Saved traced.svg");
}

main().catch(console.error);
```

The following examples use the same `Potrace` import. Examples containing `await` belong inside an async function.

## Input and output

`Potrace(image, options?)` creates an instance, with or without `new`.

| Parameter | Meaning |
| --- | --- |
| `image` | Image file path as a string, or a Buffer containing encoded image bytes |
| `options` | Optional tracing settings described below |

Input formats are those decoded by the installed Jimp version, including PNG, JPEG, BMP, TIFF, and GIF. Pass encoded image data, rather than raw RGBA pixels or SVG markup.

`.trace()` returns a Promise resolving to an SVG string. It does not write files or accept a callback. Invalid input and decoding errors reject the Promise.

```js
const image = await require("node:fs/promises").readFile("image.png");
const svg = await Potrace(image).trace();
```

Create a new instance for each trace. Tracing stores the decoded image and accumulated paths on the instance.

The default SVG contains one black filled path, which may contain multiple subpaths, with `stroke="none"` and `fill-rule="evenodd"`. Width and height are based on the input bitmap and `svgSize`.

Tracing is monochrome: pixels with weighted RGB luminance below `128` become foreground; other pixels become background. The threshold is fixed, and alpha is not used in this calculation. Composite transparent artwork onto a suitable background before tracing if needed. Original colors and image metadata are not preserved.

## Tracing options

```js
const svg = await Potrace("image.png", {
  turnpolicy: Potrace.TURNPOLICY_MINORITY,
  turdsize: 2,
  optcurve: true,
  alphamax: 1,
  opttolerance: 0.2,
  svgSize: 1,
}).trace();
```

| Option | Default | Meaning |
| --- | --- | --- |
| `turnpolicy` | `Potrace.TURNPOLICY_MINORITY` | Resolve ambiguities when decomposing bitmap outlines |
| `turdsize` | `2` | Suppress small speckles by area in bitmap pixels |
| `optcurve` | `true` | Enable curve optimization |
| `alphamax` | `1` | Corner threshold controlling the balance between corners and curves |
| `opttolerance` | `0.2` | Curve optimization tolerance |
| `svgSize` | `1` | Scale output dimensions and path coordinates by this factor |
| `opt_type` | `undefined` | Default filled output; set to `"curve"` for black stroked outlines with no fill |

Available turn policies:

| Constant | Value |
| --- | --- |
| `Potrace.TURNPOLICY_BLACK` | `"black"` |
| `Potrace.TURNPOLICY_WHITE` | `"white"` |
| `Potrace.TURNPOLICY_LEFT` | `"left"` |
| `Potrace.TURNPOLICY_RIGHT` | `"right"` |
| `Potrace.TURNPOLICY_MINORITY` | `"minority"` |
| `Potrace.TURNPOLICY_MAJORITY` | `"majority"` |

Defaults are also exposed as `Potrace.TURDSIZE`, `Potrace.OPTCURVE`, `Potrace.ALPHAMAX`, and `Potrace.OPTTOLERANCE`. Option values are merged with defaults without validation; use values of the documented types.

```js
// A 100 × 50 bitmap produces a 200 × 100 SVG.
const larger = await Potrace("image.png", { svgSize: 2 }).trace();

// Inspect the traced curves as stroked outlines.
const outlines = await Potrace("image.png", { opt_type: "curve" }).trace();
```

`svgSize` scales the traced result; it does not increase source image detail.

## Rendering a preview

Potrace returns SVG markup. To turn it into a PNG preview, install SVG2 separately:

```sh
npm install oslllo-svg2
```

The current SVG2 source requires Node.js 22+. Use a runtime compatible with the SVG2 version you install.

```js
const Svg2 = require("oslllo-svg2");

const svg = await Potrace("image.png").trace();
await Svg2(svg).png().extend(10).toFile("preview.png");
```

SVG2 is optional and is not a runtime dependency of Potrace. SVG Fixer uses the two libraries together: SVG2 renders an input SVG to a bitmap, and Potrace traces that bitmap back to a filled SVG path.

## Development

CI runs on pull requests targeting `master`, pushes to `master`, and manual dispatch. Tests cover Node.js 22 and 24 on Linux, macOS, and Windows, plus Node.js 22.12.0 on Linux to verify the minimum supported version.

The dependency overrides select patched `glob` and `minimatch` versions for the test tooling. Keep these overrides until upstream dependencies adopt the patched versions.

```sh
npm ci
npm test
```

Tests cover tracing from paths and Buffers, options, invalid input, example images, and exact SVG output comparisons against fixtures. Run the commands from the repository root.

`npm run example` traces the bundled tree image and renders previews using the development dependency `svg2png-wasm-node-10`. It writes output files under `example/`. The declared `npm run debug` command currently points to a missing `test/debug/debug.js` file and is not usable in this checkout.

### Releases

Releases run from `master` through Release Please. Conventional commits update the release PR; merging it creates the GitHub release and starts npm publishing. The workflow checks out that exact release tag, installs locked dependencies, runs tests on Node.js 24, checks package contents, and publishes with provenance.

Repository settings must allow GitHub Actions to create pull requests. If bot-created release PRs need to trigger CI, set the optional `RELEASE_PLEASE_TOKEN` secret; otherwise the workflow uses `GITHUB_TOKEN`. For npm trusted publishing, configure this package's trusted publisher as GitHub Actions with owner `oslllo`, repository `potrace`, and workflow filename `cd.release.yml`, and allow direct `npm publish`. The workflow supports OIDC authentication without an npm token. The existing `NPM_AUTH_TOKEN` secret remains a fallback when trusted publishing is not configured; it must be a valid token with publish permission and the appropriate 2FA bypass setting for automation. Prefer trusted publishing for future releases.

If npm publishing fails after the GitHub release was created, run **CD/Release** manually from `master` and provide the existing release tag, such as `v6.0.0`. Only published, stable GitHub releases with matching package versions can be retried. Publishing an already published npm version will fail; this does not create or bump a version.

## Changelog and license

See [CHANGELOG.md](CHANGELOG.md) for release history and [LICENSE](LICENSE) for the GPL-2.0 license.

Based on [Potrace JS](https://github.com/kilobtye/potrace) by kilobtye and the original Potrace algorithm by Peter Selinger. The project was motivated by output differences discussed in [node-potrace issue #7](https://github.com/tooolbox/node-potrace/issues/7).
