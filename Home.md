# Documentation

> [!NOTE]
> This Wiki is automatically synced from [`docs/`](https://github.com/j4ger/animatix/tree/main/docs) in [`j4ger/animatix`](https://github.com/j4ger/animatix).
> For interactive examples and the browser playground, visit **[amx.j4ger.dev](https://amx.j4ger.dev/)**.

## Start here

- [Language tour](https://amx.j4ger.dev/learn/) — learn through animated examples.
- [Showcase](https://amx.j4ger.dev/showcase/) — play finished scenes live in the browser.
- [Examples](https://github.com/j4ger/animatix/blob/main/examples/README.md) — run and adapt `.amx` files.
- [Content catalog](Content-Catalog) — shared public scene sources across the site, Playground, and native examples.
- [Desktop workbench](Desktop-Workbench) — preview, review timing, and navigate to source.
- [Video clips](Video-Clips) — trim, crop, annotate and mix local footage.
- [Narration](Narration) — record, compare takes, and share a narrated scene.
- [Build and run](Build-and-Run) — native tools, Nix shells, and export setup.
- [Browser player](https://github.com/j4ger/animatix/blob/main/web/README.md) — embed animations and build the website.

## Write animations

| Reference | Covers |
| --- | --- |
| [Language](Language-Specification) | Syntax, timing, expressions, imports, and composition |
| [Primitives](Primitives) | Shapes, text, plots, audio, and containers |
| [Properties](Property-Reference) | Types, applicability, and animation support |
| [Camera moves](Camera-Moves) | Compose, ease and review single-target, group and layered shots |
| [Orthographic model spaces](Language-Specification#orthographic-model-spaces) | 3D placement, camera moves, face slots, camera-facing labels, curves, and height fields |
| [Effects](Effects) | Effect chains, parameters, and support regions |
| [Visual review](Visual-Review) | Storyboards, audit evidence, and regression checks |

## Contribute

Start with the [contribution guide](https://github.com/j4ger/animatix/blob/main/CONTRIBUTING.md). For implementation details:

- [Architecture](Architecture) and [timeline ECS contract](Timeline-ECS)
- [Performance evaluation](Performance-Evaluation)
- [GUI design language](GUI-Design-Language) and [application identity](Application-Identity)
- [Cloudflare Pages deployment](Cloudflare-Pages-Deployment) — production Pages Git integration and SDK artifact publishing

## Plans and design notes

[Roadmap](Roadmap) tracks remaining work. Completed work and historical evidence live in git history.

- [Orthographic model design and measurements](Orthographic-Model-Design)
