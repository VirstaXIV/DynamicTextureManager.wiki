# Dynamic Texture Manager

Documentation for the [Dynamic Texture Manager](https://github.com/VirstaXIV/DynamicTextureManager) Dalamud plugin — a Penumbra companion that stamps decals onto gear and skin, converts hair and tails to an animated glowing effect, and builds the result as a persistent Penumbra mod.

Two tracks live here: a **user guide** for people using the plugin, and **technical documentation** that fully discloses how each mechanism works, including the formulas and reverse-engineered shader facts the implementation is built on.

> **Versions**: the guide tracks the **beta** channel. On stable 0.9.0 the UI still says **dTexture** where newer builds say **canvas group**, and per-group mod priority is beta-only — everything else applies to both. In the technical pages, code identifiers keep the original `DTexture` naming regardless of UI terms.

## User guide

1. [[Getting Started]]
2. [[Sources]]
3. [[Decals]]
4. [[Hair and the Animated Effect]]
5. [[Library, Settings and Troubleshooting|Library-Settings-and-Troubleshooting]]

## Technical documentation

1. [[Colorset Decals and the ID Map]]
2. [[Surface Projection and Decal Baking]]
3. [[The Composite and Build Pipeline]]
4. [[The Animated Effect]]
5. [[The 3D Preview System]]

The technical pages cite the source files that implement each mechanism; the code is the authority, the pages explain it. If a page and the code disagree, the code wins — please open an issue.
