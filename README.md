# Jubilee Toon Controls
An original cast of illustrated, living controls: real native input state, elastic hand-inked animation, self-contained images and zero runtime dependencies.

**Target:** 45 independent controls. Source implements 3; browser and release status verified separately.

- [Live gallery](https://brajesh31-dev.github.io/jubilee-toon-controls/)
- [Installation](docs/INSTALL.md)
- [Interaction and accessibility](docs/ACCESSIBILITY.md)
- [Motion system](docs/MOTION.md)
- [API](docs/API.md)

## Components

| Control | Package |
|---|---|
| Bellhop Bell | `@brajesh31-dev/jubilee-bellhop` |
| Lantern Switch | `@brajesh31-dev/jubilee-lantern-switch` |
| Air-Pump Range | `@brajesh31-dev/jubilee-pump-range` |

## Build and verification

`npm run check` validates one-file modules and embedded WebP layers. `npm test` runs the real interactions in three widths with reduced motion. Local archive scripts verify exact installed bytes. Release through GitHub Packages and immutable release assets, not public npm.

Original artwork, source and code under MIT. No external character artwork or protected music.
