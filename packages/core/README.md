# @tbib-mindmap-viewer/core

[![npm](https://img.shields.io/npm/v/@tbib-mindmap-viewer/core.svg?color=6366f1)](https://www.npmjs.com/package/@tbib-mindmap-viewer/core)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Framework-agnostic engine behind the TBiB mindmap viewer: a markdown parser, two tree layout algorithms and SVG / PDF export helpers. It has no React dependency and runs in any browser or bundler.

For ready-made React components, see [`@tbib-mindmap-viewer/react`](https://www.npmjs.com/package/@tbib-mindmap-viewer/react). A live demo is at <https://tbib-mindmap.vercel.app/>.

## Install

```bash
npm install @tbib-mindmap-viewer/core
```

## What's inside

| Export | What it does |
|---|---|
| `parseMarkdownToTree(markdown)` | Turns headings (`#`, `##`, `###`) and nested bullet lists into a `TreeNode` tree. |
| `computeLayout(tree, type)` | Assigns `x`, `y`, `width` and `height` to every node. `type` is `'Horizontal'` (left to right) or `'Center'` (branches balanced on both sides of the root). |
| `getBoundingBox(node)` | Returns `{ minX, minY, maxX, maxY }` for a laid-out tree, useful for fit-to-screen. |
| `getNodeWidth` / `getNodeHeight` / `assignDimensions` | Size helpers used by the layout. |
| `downloadSvg(svgElement, filename?)` | Serialises an `<svg>` element and triggers a download. |
| `exportPdf(layout, filename?)` | Renders the map to a high-resolution PDF with `jspdf`. |
| `DEPTH_INLINE_STYLES`, `DEPTH_INLINE_STYLES_DARK`, `STROKE_TOKENS`, `GLASS_TOKENS` | Colour tokens per depth and node variant, for light and dark themes. |
| Types | `TreeNode`, `LayoutType`, `NodeVariant`, `NodeSide`, `BoundingBox`, `DepthTokens`. |

## Usage

```ts
import {
  parseMarkdownToTree,
  computeLayout,
  getBoundingBox,
  exportPdf,
} from '@tbib-mindmap-viewer/core';

const markdown = `
# Project Plan
## Phase 1: Planning
## Phase 2: Execution
- Development
- Testing
## Phase 3: Launch
`;

const tree = parseMarkdownToTree(markdown);   // 1. markdown -> tree
const layout = computeLayout(tree, 'Center'); // 2. tree -> coordinates
const box = getBoundingBox(layout);           // 3. size of the whole map

console.log(layout.x, layout.y, layout.children.length, box);

await exportPdf(layout, 'project-plan.pdf');  // 4. optional export
```

Each `TreeNode` carries `id`, `label`, `depth`, `children`, an optional `collapsed` flag and, in the `Center` layout, the `side` (`'left'` or `'right'`) of the root it sits on.

## License

MIT © [itzHamza](https://github.com/itzHamza). Source: <https://github.com/itzHamza/tbib-mindmap>.
