<a id="english"></a>

# Rust Data Structures for Learning

[![GitHub Pages](https://github.com/bearfighting/rusty-structures/actions/workflows/publish-book.yml/badge.svg?branch=main)](https://github.com/bearfighting/rusty-structures/actions/workflows/publish-book.yml)
![Rust Edition](https://img.shields.io/badge/Rust-2024-orange?logo=rust)
![Textbook](https://img.shields.io/badge/Textbook-English%20%2B%20Chinese-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[简体中文](#chinese)

This repository is a learning-focused collection of data structures implemented in Rust. Readable implementations, explicit invariants and complexity notes, and a bilingual textbook help readers understand how the structures work while practicing Rust ownership, borrowing, and iterators.

The project prioritizes core algorithms, API design, and implementation trade-offs. It is not a replacement for Rust's standard library and does not promise comparable performance.

## Project features

- Covers sequential containers, linked lists, hash structures, heaps, trees, graphs, and range queries.
- Emphasizes safe Rust, ownership boundaries, important invariants, edge cases, and operation complexity.
- Documents APIs and examples with Rustdoc so readers can learn from the code.
- Includes a Chinese and English Quarto textbook maintained alongside the same Rust implementations.
- Includes `iterator-lab`, a set of integrated examples combining data structures with Rust iterators.

## Data structures

- Sequential containers: `Vector`, `Stack`, `Queue`, `Deque`, `FixedCapacityQueue`
- Linked lists: `SinglyLinkedList`, `DoublyLinkedList`
- Hash and probabilistic structures: `HashMap`, `HashSet`, `BloomFilter`, `SkipListMap`, `SkipListSet`
- Other collections and caching: `BitSet`, `LruCache`
- Priority queues: `BinaryHeap`, `DaryHeap`, `PriorityQueue`, `IndexPriorityQueue`
- Trees and prefix structures: binary search trees, AVL trees, red-black trees, B-trees, B+ trees, tries, radix tries, persistent trees, and maps
- Graphs: adjacency-list and adjacency-matrix representations, with DFS, BFS, connected components, topological sorting, and shortest-path algorithms
- Range and query structures: `DisjointSet`, `FenwickTree`, `SegmentTree`, `LazySegmentTree`, `SparseTable`

Refer to each type's Rustdoc for its API, semantics, and complexity. See [ARCHITECTURE.md](ARCHITECTURE.md), [PROJECT_PLAN.md](PROJECT_PLAN.md), and [ROADMAP.md](ROADMAP.md) for module structure, design conventions, and plans.

## Quick start

Install the stable Rust toolchain, clone the repository, and run these commands from the repository root:

```sh
cargo test --workspace
cargo fmt --check
cargo run -p iterator-lab
```

`cargo test --workspace` runs the library, workspace members, and doctests. `iterator-lab` runs the integrated examples used by the textbook. The crate is not currently published to crates.io; to use it as a dependency, add the `data-structures` library through a local Cargo path dependency.

## Textbook and bilingual site

The Chinese textbook sources are in [`book/`](book/), and the English edition is in [`book/en/`](book/en/). Translation terminology and style are recorded in [`book/TRANSLATION_GLOSSARY.md`](book/TRANSLATION_GLOSSARY.md). Chapters are maintained against the corresponding implementations and Rustdoc examples.

Install the [Quarto CLI](https://quarto.org/docs/get-started/) to build the bilingual HTML site. See the [textbook build guide](book/README.md) for commands, local preview, PDF font requirements, and the content maintenance workflow. GitHub Actions builds and publishes the site when textbook sources, related Rust code, or build configuration change on `main`.

## Repository layout

- `src/`: data structure implementations and Rustdoc
- `book/`: Chinese textbook, English edition, diagrams, and Quarto configuration
- `iterator-lab/`: integrated examples used by the textbook
- `visualizer-wasm/`: prototype crate for a Rust/WASM visualizer
- `ARCHITECTURE.md`, `PROJECT_PLAN.md`, `ROADMAP.md`: architecture, design conventions, and plans

See [VISUALIZER_DESIGN.md](VISUALIZER_DESIGN.md) and [VISUALIZER_ROADMAP.md](VISUALIZER_ROADMAP.md) for the visualizer design and staged plan.

---

<a id="chinese"></a>

# Rust 数据结构学习项目

[English](#english)

这是一个以学习和教学为目标的 Rust 数据结构实现集合。项目通过可读的实现、明确的不变量和复杂度说明，以及配套的中英双语教材，帮助读者理解数据结构的工作方式，并练习 Rust 的所有权、借用和迭代器。

项目优先呈现核心算法、API 设计和实现取舍，不是 Rust 标准库的替代品，也不以与标准库相同的性能为目标。

## 项目特点

- 覆盖线性容器、链表、哈希结构、堆、树、图和区间查询等主题。
- 关注安全 Rust、所有权边界、关键不变量、边界行为与操作复杂度。
- 为数据结构提供 Rustdoc 文档和示例，便于从 API 直接学习。
- 提供中英文 Quarto 教材，章节与代码示例围绕同一套 Rust 实现维护。
- 提供 `iterator-lab` 综合练习，展示多个结构与 Rust 迭代器的组合用法。

## 数据结构范围

- 线性容器：`Vector`、`Stack`、`Queue`、`Deque`、`FixedCapacityQueue`
- 链表：`SinglyLinkedList`、`DoublyLinkedList`
- 哈希与概率结构：`HashMap`、`HashSet`、`BloomFilter`、`SkipListMap`、`SkipListSet`
- 其他集合与缓存：`BitSet`、`LruCache`
- 优先队列：`BinaryHeap`、`DaryHeap`、`PriorityQueue`、`IndexPriorityQueue`
- 树与前缀结构：二叉搜索树、AVL 树、红黑树、B 树、B+ 树、Trie、Radix Trie、持久化树与映射
- 图：邻接表和邻接矩阵表示，支持 DFS、BFS、连通分量、拓扑排序及最短路径算法
- 区间与查询：`DisjointSet`、`FenwickTree`、`SegmentTree`、`LazySegmentTree`、`SparseTable`

具体 API、操作语义和复杂度以各类型的 Rustdoc 为准。模块分层与设计约定见 [ARCHITECTURE.md](ARCHITECTURE.md)、[PROJECT_PLAN.md](PROJECT_PLAN.md) 和 [ROADMAP.md](ROADMAP.md)。

## 快速开始

需要安装 Rust stable 工具链。克隆仓库后，在根目录运行：

```sh
cargo test --workspace
cargo fmt --check
cargo run -p iterator-lab
```

`cargo test --workspace` 会运行库、workspace 成员和 doctest。`iterator-lab` 会运行教材配套的综合示例。作为依赖使用时，当前项目尚未发布到 crates.io；可在本地 Cargo workspace 中通过路径依赖使用库 crate `data-structures`。

## 教材与双语站点

中文教材源文件位于 [`book/`](book/)，英文教材位于 [`book/en/`](book/en/)，译名与风格规则记录在 [`book/TRANSLATION_GLOSSARY.md`](book/TRANSLATION_GLOSSARY.md)。每章优先与对应实现和 Rustdoc 示例保持一致。

要构建 HTML 双语站点，需要安装 [Quarto CLI](https://quarto.org/docs/get-started/)。详细命令、本地预览、PDF 字体要求和内容维护流程见[教材构建说明](book/README.md)。GitHub Actions 会在教材、相关 Rust 源码或构建配置变更推送到 `main` 时构建并发布站点。

## 仓库结构

- `src/`：数据结构库实现与 Rustdoc
- `book/`：中文教材、英文译本、图示及 Quarto 配置
- `iterator-lab/`：教材中的跨结构综合示例
- `visualizer-wasm/`：Rust/WASM 可视化工具原型 crate
- `ARCHITECTURE.md`、`PROJECT_PLAN.md`、`ROADMAP.md`：架构、设计约定与计划

可视化工具的设计与阶段计划见 [VISUALIZER_DESIGN.md](VISUALIZER_DESIGN.md) 和 [VISUALIZER_ROADMAP.md](VISUALIZER_ROADMAP.md)。
