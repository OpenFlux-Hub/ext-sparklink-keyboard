# OpenFlux SparkLink Keyboard Extension

OpenFlux SDK v1 flagship device extension (1st package) for SparkLink PlayJoy magnetic-axis keyboards.

## Extension Metadata (OpenFlux SDK v1)

- **Repository**: `OpenFlux-Hub/ext-sparklink-keyboard`
- **Extension ID**: `sparklink-keyboard`
- **Type**: `device`
- **Version**: `1.0.0`
- **SDK API Version**: `1`
- **Entry**: `./src/index.js`
- **Permissions**: `webhid`, `storage`, `notify`
- **Provides**: `cap:rgb.live-frame@1`, `cap:profile.slot@1`

## Self-Contained Architecture

This repository is a standalone Git repository with zero parent-directory (`../../`) imports.
Shared host dependencies (`react`, `lucide-react`, and `@openflux/ui-kit`) are externalized by
`build-afext.mjs` and resolved at runtime via `globalThis.__ASTRAFLUX_HOST_SHARED__`.

## Build & Verify (Local)

From an OpenFlux-HUB workspace:

```bash
node source/tools/build-afext.mjs ../ext-repos/ext-sparklink-keyboard
```

This compiles `src/index.js` into a single-file ESM `entry.mjs`, runs all 6 `verify-ext.mjs`
compliance gates, and packs a signed or unsigned `.afext` archive.
