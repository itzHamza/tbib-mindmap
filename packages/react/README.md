# @tbib-mindmap-viewer/react

[![npm](https://img.shields.io/npm/v/@tbib-mindmap-viewer/react.svg?color=6366f1)](https://www.npmjs.com/package/@tbib-mindmap-viewer/react)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Interactive React mindmap component for markdown. Pan, pinch-zoom, collapse branches and export to SVG or PDF. Built on [`@tbib-mindmap-viewer/core`](https://www.npmjs.com/package/@tbib-mindmap-viewer/core), which is re-exported from this package.

Live demo: <https://tbib-mindmap.vercel.app/>

## Install

```bash
npm install @tbib-mindmap-viewer/react framer-motion
```

Peer dependencies: `react >= 18`, `react-dom >= 18`, `framer-motion >= 10`.

## Usage

```tsx
import { useRef, useState } from 'react';
import { Mindmap, MindmapController, type MindmapHandle } from '@tbib-mindmap-viewer/react';

const MARKDOWN = `
# Artificial Intelligence
## Machine Learning
- Supervised Learning
- Unsupervised Learning
## Deep Learning
- Transformers
`;

export function App() {
  const ref = useRef<MindmapHandle>(null);
  const [theme] = useState<'light' | 'dark'>('dark');

  return (
    <div style={{ position: 'relative', width: '100%', height: '80vh' }}>
      <div style={{ position: 'absolute', top: 16, right: 16, zIndex: 30 }}>
        <MindmapController
          onZoomIn={() => ref.current?.zoomIn()}
          onZoomOut={() => ref.current?.zoomOut()}
          onFit={() => ref.current?.fitScreen()}
          onDownloadSVG={() => ref.current?.downloadSVG('map.svg')}
          onExportPDF={() => ref.current?.exportAsPDF('map.pdf') ?? Promise.resolve()}
          zoomLevel={ref.current?.zoomLevel ?? 1}
          theme={theme}
        />
      </div>
      <Mindmap ref={ref} content={MARKDOWN} type="Center" nodeVariant="filled" theme={theme} />
    </div>
  );
}
```

## `<Mindmap />` props

| Prop | Type | Default | Description |
|---|---|---|---|
| `content` | `string` | required | Markdown with headings and bullet lists. |
| `type` | `'Horizontal' \| 'Center'` | `'Horizontal'` | Layout algorithm. |
| `nodeVariant` | `'filled' \| 'stroke' \| 'glass'` | `'filled'` | Node style. |
| `theme` | `'light' \| 'dark'` | `'light'` | Colour theme. |
| `className`, `style` | | | Applied to the container. |
| `onNodeClick` | `(node: TreeNode) => void` | | Called when a node is clicked. |

The `ref` exposes `zoomIn()`, `zoomOut()`, `fitScreen()`, `downloadSVG(filename?)`, `exportAsPDF(filename?)` and `zoomLevel`.

`<MindmapController />` is an optional floating toolbar (zoom, fit, fullscreen, SVG and PDF export). See the [main README](https://github.com/itzHamza/tbib-mindmap#readme) for its full props.

## Touch support

One finger pans, two fingers pinch-zoom around the touch point.

## License

MIT © [itzHamza](https://github.com/itzHamza). Source: <https://github.com/itzHamza/tbib-mindmap>.
