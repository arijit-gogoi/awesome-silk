# Awesome Silk [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of libraries, tools, applications and resources for
[Silk](https://github.com/silk-lang/silk), a systems language with ownership, typed failures and
effects.

Silk is alpha: a new compiler build ships almost every day, and packages pin the Silk version
they build with (`silk-version` in `silk.toml`). Check a project's pin before you depend on it.

## Contents

- [Official](#official)
- [Resources](#resources)
- [Libraries](#libraries)
  - [Databases and data](#databases-and-data)
  - [Graphics, fonts and layout](#graphics-fonts-and-layout)
  - [JavaScript](#javascript)
- [UI](#ui)
- [Applications](#applications)
- [Examples and benchmarks](#examples-and-benchmarks)
- [Tools](#tools)
  - [Editors](#editors)
  - [Build and CI](#build-and-ci)

## Official

- [silk](https://github.com/silk-lang/silk) - The compiler, standard library and toolchain manager.
- [silklang.org](https://silklang.org) - Home page, [docs](https://silklang.org/docs),
  [playground](https://silklang.org/playground) and [releases](https://silklang.org/releases).

## Resources

- [The Silk book](https://silklang.org/docs/book/overview) - The language from first program to
  effects, ownership and compile-time work.
- [A tour of Silk](https://silklang.org/docs/get-started/a-tour-of-silk) - The language on one page.
- [Standard library reference](https://silklang.org/docs/std/overview) - Every stdlib module.
- [Diagnostic codes](https://silklang.org/docs/appendix/diagnostic-codes) - What each compiler
  error means.
- [docs](https://github.com/silk-lang/docs) - Source of the documentation site.

## Libraries

### Databases and data

- [lib-sqlite](https://github.com/silk-lang/lib-sqlite) - SQLite compiled from its amalgamation
  into the program: connections, prepared statements, transaction guards.
- [lib-crdt](https://github.com/silk-lang/lib-crdt) - Collaborative document store with rich
  text: deltas in a causal graph, replicas converge without a central server.

### Graphics, fonts and layout

- [lib-graphics](https://github.com/silk-lang/lib-graphics) - Geometry, image codecs, vector
  rasterization, atlases and CPU/GPU scene rendering.
- [lib-fonts](https://github.com/silk-lang/lib-fonts) - Font parsing, shaping, outlines,
  rasterization, face matching and collections.
- [lib-svg](https://github.com/silk-lang/lib-svg) - SVG parsing, layout, text and CPU/GPU
  rendering.
- [lib-css](https://github.com/silk-lang/lib-css) - CSS parsing, selectors, cascade, layout,
  CSSOM and Typed OM.
- [silk-layout](https://github.com/silk-lang/silk-layout) - Spec-first block and flexbox layout
  with replaceable measurement services.
- [lib-native](https://github.com/silk-lang/lib-native) - Native windows, WebGPU (Dawn and
  browser) and browser integration runtimes.

### JavaScript

- [lib-silkjs](https://github.com/silk-lang/lib-silkjs) - SilkJS, a rewrite of QuickJS in Silk
  without C bindings.
- [silkjsruntime](https://github.com/julia-script/silkjsruntime) - Node.js-compatible runtime
  powered by SilkJS.

## UI

- [SilkUI](https://github.com/silk-lang/SilkUI) - UI framework: retained tree, desktop window,
  WebGPU canvas and DOM hosts, React/Foldkit/JS adapters, inspector.
- [loom](https://github.com/silk-lang/loom) - Elm-style UI framework in Silk: model, messages,
  `update` and a pure `view`.
- [modules](https://github.com/silk-lang/modules) - Workspace that holds the official libraries
  and UI frameworks together under one Silk pin.

## Applications

- [glint](https://github.com/silk-lang/glint) - Vocal resonance and pitch analysis studio in
  Silk, Loom and Tailwind CSS.
- [silk-studio](https://github.com/julia-script/silk-studio) - Native and browser design editor.
- [tenet](https://github.com/julia-script/tenet) - Proof language for EVM contracts, with its
  compiler written in Silk.
- [silk-ui-css-demo](https://github.com/silk-lang/silk-ui-css-demo) - A SilkUI React app styled
  with Tailwind CSS 4.

## Examples and benchmarks

- [examples](https://github.com/silk-lang/examples) - Official examples and the templates
  `silk init --template` uses.
- [silk-examples](https://github.com/arijit-gogoi/silk-examples) - Small programs on Windows
  (fibers, threads, sockets, WebSockets, raylib, OpenCL) and benchmarks against C, Zig and Rust.
- [ui-renderers-benchmark](https://github.com/julia-script/ui-renderers-benchmark) - Per-phase
  benchmark of SilkUI against other UI engines.
- [bench-harnesses](https://github.com/silk-lang/bench-harnesses) - Lets C, Rust or Go programs
  take part in a `silk.bench` suite.

## Tools

### Editors

- [silk-vscode](https://github.com/silk-lang/silk-vscode) - VS Code extension: highlighting and
  the compiler's language server.
- [tree-sitter-silk](https://github.com/silk-lang/tree-sitter-silk) - Tree-sitter grammar.
- [silk-js](https://github.com/silk-lang/silk-js) - Silk highlighting for Shiki and TanStack
  Highlight.

### Build and CI

- [action](https://github.com/silk-lang/action) - GitHub Action that installs Silk and keeps its
  build cache between runs.
- [homebrew-tap](https://github.com/silk-lang/homebrew-tap) - Homebrew formula for Silk.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first.
