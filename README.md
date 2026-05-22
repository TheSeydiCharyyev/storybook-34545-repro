# Reproduction — Storybook issue #34545

`.mdx` files fail to compile with Vite. The MDX compiler emits `providerImportSource`
as a raw `file://` URL, which Vite's `vite:import-analysis` plugin cannot resolve.

- Issue: https://github.com/storybookjs/storybook/issues/34545
- Fix PR: https://github.com/storybookjs/storybook/pull/34841

## Steps to reproduce

1. `npm install`
2. `npm run storybook`
3. Open the **Intro** docs page at http://localhost:6007

## Result

The Intro page fails to render (`Failed to fetch dynamically imported module: .../src/Intro.mdx`).
The dev server logs:

```
Failed to resolve import "file:///.../@storybook/addon-docs/dist/mdx-react-shim.js" from "src/Intro.mdx".
Plugin: vite:import-analysis
```

The MDX compiler emits a `file://` URL as an import specifier:

```js
import { useMDXComponents as _provideComponents } from "file:///.../mdx-react-shim.js";
```

`providerImportSource` is set from `import.meta.resolve(...)`, which returns a `file://`
URL in Node ESM — Vite cannot resolve `file://` URL specifiers.

## Environment

- `@storybook/react-vite` + `@storybook/addon-docs` 10.4, Vite 5, Node 22 (Windows)
- Exact dependency tree is locked in `package-lock.json` — `npm install` reproduces it.
