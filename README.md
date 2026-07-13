# micro-layout

A **lightweight CSS layout utility library** — flexbox grid, responsive containers, and spacing helpers. No dependencies, ~2KB gzipped.

[![MIT License](https://img.shields.io/github/license/AliMahmoudDev/micro-layout?style=flat-square)](https://github.com/AliMahmoudDev/micro-layout/blob/main/LICENSE)
[![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)

---

## Why micro-layout?

- **~2KB gzipped** — add layout utilities without the bloat
- **No dependencies** — pure CSS, works with any framework
- **Familiar API** — inspired by Tailwind / Tachyons but minimal
- **Responsive** — built-in breakpoints for mobile-first design

## Installation

```bash
npm install micro-layout
```

Or use via CDN:

```html
<link rel="stylesheet" href="https://unpkg.com/micro-layout/src/micro-layout.css" />
```

## Quick Start

```html
<!-- Responsive 3-column grid -->
<div class="container">
  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
    <div class="p-4">Column 1</div>
    <div class="p-4">Column 2</div>
    <div class="p-4">Column 3</div>
  </div>
</div>
```

```html
<!-- Flexbox centering -->
<div class="flex items-center justify-center h-screen">
  <div class="text-center">Centered content</div>
</div>
```

## What's Included

### Container
| Class | Description |
|-------|-------------|
| `.container` | Centered, max-width 1200px |
| `.container--sm` | Max-width 640px |
| `.container--md` | Max-width 960px |
| `.container--lg` | Max-width 1280px |
| `.container--xl` | Max-width 1440px |
| `.container--fluid` | Full width |

### Flexbox
| Class | Description |
|-------|-------------|
| `.flex` / `.inline-flex` | Display flex |
| `.flex-row` / `.flex-col` | Direction |
| `.items-center` | Align items center |
| `.justify-between` | Space between |
| `.gap-4` | Gap: 1rem |

### Grid
| Class | Description |
|-------|-------------|
| `.grid` | Display grid |
| `.grid-cols-2` | 2 equal columns |
| `.grid-cols-3` | 3 equal columns |
| `.col-span-2` | Span 2 columns |

### Spacing
| Class | Description |
|-------|-------------|
| `.p-4` / `.px-4` / `.py-4` | Padding |
| `.m-auto` / `.mx-auto` | Margin auto |
| `.mt-4` / `.mb-4` | Margin top/bottom |

### Responsive
| Prefix | Breakpoint |
|--------|-----------|
| `sm:` | max-width: 639px |
| `md:` | 640px – 1023px |
| `lg:` | min-width: 1024px |

## Usage with React

```tsx
import 'micro-layout/src/micro-layout.css';

function App() {
  return (
    <div className="container py-4">
      <div className="flex items-center justify-between">
        <h1>My App</h1>
        <nav className="flex gap-4">...</nav>
      </div>
    </div>
  );
}
```

## Contributing

1. Fork the repo
2. Add your utility classes to `src/micro-layout.css`
3. Submit a pull request

## License

[MIT](./LICENSE) — Made with ❤️ by [Ali Mahmoud](https://github.com/AliMahmoudDev)
