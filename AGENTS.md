# AGENTS.md: working on KronuzTheme

This repository is the canonical, editor-independent source and generator for the
Kronuz color theme.

## Golden rule

Never hand-edit generated themes. Change `src/theme.json`, the named palette, or
an emitter in `build.mjs`, then run:

```sh
npm run build
```

Commit `dist/` together with the source change. If sibling repositories are present,
the build also updates their generated files; commit those outputs in their respective
repositories.

## Ownership

- `src/theme.json`: preserved dark token source plus explicitly nested target UI inputs.
- `build.mjs`: palette, light derivation, normalized scopes, and target emitters.
- `dist/`: generated, self-contained release artifacts.
- Editor manifests, packaging, screenshots, UI assets, and editor-specific
  configuration belong in the editor repositories, not here.

## Sibling layout

The supported sibling names are `kronuz-theme-vscode`, `kronuz-theme-sublime`
(`Kronuz-Theme` temporarily), and `KronuZSH`.

## Validation

Run `npm run build` twice. The second build must leave every repository clean. Validate
JSON outputs with a JSON parser and TextMate plist outputs with `plutil -lint`.
