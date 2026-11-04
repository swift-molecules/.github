# Swift Molecules

Use this organization when you need one domain modelled on top of atoms: buffers and collections, memory allocation, async coordination, parsing, trees and graphs, or symmetry and geometry. It is Layer 2 of the [Swift Institute](https://github.com/swift-institute), and a molecule depends only on [swift-atoms](https://github.com/swift-atoms) and on other molecules. For a specification, look in [swift-standards](https://github.com/swift-standards). For I/O, rendering and anything opinionated, look in [swift-compositions](https://github.com/swift-compositions).

## Start here

- [swift-async-stream](https://github.com/swift-molecules/swift-async-stream): a concrete, non-erased `AsyncSequence` with reactive combinators
- [swift-memory-allocation](https://github.com/swift-molecules/swift-memory-allocation): allocators that carve a memory region into slots
- [swift-buffer-ring](https://github.com/swift-molecules/swift-buffer-ring): circular, count-tracked storage with double-ended access
- [swift-builder](https://github.com/swift-molecules/swift-builder): a shared, macro-free result-builder grammar
- [swift-binary-parser](https://github.com/swift-molecules/swift-binary-parser): byte-stream deserialization that keeps borrowed cursors out of closures
- [swift-graph](https://github.com/swift-molecules/swift-graph): an immutable directed graph with traversals and analyses
