# Swift Molecules

Swift packages built from atoms alone — Layer 2 of the [Swift Institute](https://github.com/swift-institute) ecosystem.

## What this is

Small, composable packages that each model a single domain: buffers and collections, memory allocation, async coordination, parsing, trees and graphs, symmetry and geometry, and more. A molecule depends only on [swift-atoms](https://github.com/swift-atoms) (Layer 1, what must exist) and on other molecules. The [standards](https://github.com/swift-standards) and [compositions](https://github.com/swift-compositions) layers above build on these packages.

## Start here

| Package | What it gives you |
|---|---|
| [swift-async-stream](https://github.com/swift-molecules/swift-async-stream) | A concrete, non-erased AsyncSequence type with reactive combinators — merge, zip, debounce, throttle, multicast |
| [swift-memory-allocation](https://github.com/swift-molecules/swift-memory-allocation) | Allocators that carve a memory region into slots — passthrough System, bump Arena, O(1) fixed-size Pool |
| [swift-buffer-ring](https://github.com/swift-molecules/swift-buffer-ring) | Circular, count-tracked storage with wrap-around slots and double-ended access |
| [swift-builder](https://github.com/swift-molecules/swift-builder) | A shared, macro-free result-builder grammar for declarative element collection |
| [swift-binary-parser](https://github.com/swift-molecules/swift-binary-parser) | Byte-stream deserialization via a defunctionalized parser engine that keeps borrowed byte cursors out of closures |
| [swift-graph](https://github.com/swift-molecules/swift-graph) | An immutable directed graph with traversals and analyses — DFS, BFS, topological order, SCCs, cycles, reachability |

## Browse everything

The [repositories tab](https://github.com/orgs/swift-molecules/repositories) lists every package with its description. Narrow it down:

[buffer](https://github.com/orgs/swift-molecules/repositories?q=buffer) · [async](https://github.com/orgs/swift-molecules/repositories?q=async) · [tree](https://github.com/orgs/swift-molecules/repositories?q=tree) · [parser](https://github.com/orgs/swift-molecules/repositories?q=parser) · [set](https://github.com/orgs/swift-molecules/repositories?q=set) · [symmetry](https://github.com/orgs/swift-molecules/repositories?q=symmetry) · [geometry](https://github.com/orgs/swift-molecules/repositories?q=geometry) · [memory](https://github.com/orgs/swift-molecules/repositories?q=memory)

## Conventions

Every package in this organization adheres to a shared set of conventions:

- **Nest.Name naming** — no compound type names; `File.Directory.Walk`, never `FileDirectoryWalk`.
- **Typed throws end-to-end** — `throws(Domain.Error)`, not `any Error`.
- **One type per file** — predictable navigation, minimal merge conflicts.
- **`~Copyable` by default** — types opt into `Copyable`, not out of it.
- **`~Escapable` for views** — pointer-based views cannot outlive their base.
- **Strict memory safety** — enabled on every target; every unsafe-pointer site carries explicit `unsafe` vocabulary.
- **Multi-target per package** — Core + variants + umbrella; import the narrow variant you need.

## How to use a package

Each package is a separate Swift Package Manager package with its own repository — add the one you need directly:

```swift
dependencies: [
    .package(url: "https://github.com/swift-molecules/swift-async-stream.git", branch: "main")
]
```

See each package's README for current products, platforms, and umbrella-vs-variant choices.

## Status

Public alpha. Packages are released repository by repository; APIs may change until first tagged releases.

Maintained by [Coen ten Thije Boonkkamp](https://github.com/coenttb) — contributions welcome via pull request.

## License

All packages in this organization use the Apache License 2.0.
