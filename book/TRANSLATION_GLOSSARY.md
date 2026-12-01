# 中英术语表与翻译风格

本文档是《用 Rust 学数据结构与算法》英文版及双语 HTML 的翻译基准。新增章节、修订术语和校对译文时，应优先遵循此表；若某个术语在具体语境中需要不同译法，应在首次出现处说明，并保持该章节一致。

## 核心术语

| 中文 | English | 使用说明 |
|---|---|---|
| 数据结构 | data structure | 泛指；章节标题按英文习惯使用复数时可写 `Data Structures`。 |
| 算法 | algorithm |  |
| 接口 | interface | 泛指抽象或公开接口；Rust 的 `trait` 保留称 `trait`，不要统译为 interface。 |
| 抽象数据类型 | abstract data type (ADT) | 首次给出全称和缩写，后续用 ADT。 |
| 不变量 | invariant | 强调必须持续成立的状态条件时使用 `invariant`；复合词用 `representation invariant`（表示不变量）。 |
| 状态 | state |  |
| 表示 | representation | 数据结构内部状态的组织方式；避免与图表的“表示”混淆。 |
| 操作 | operation | API 操作或算法操作；具体 Rust 方法称 method。 |
| 复杂度 | complexity | 需要时明确 `time complexity` 或 `space complexity`。 |
| 时间复杂度 | time complexity |  |
| 空间复杂度 | space complexity |  |
| 摊还复杂度 | amortized complexity | 不译成 average complexity；首次解释这是对一串操作的总成本分析。 |
| 摊还成本 | amortized cost |  |
| 最坏情况 | worst case |  |
| 平均情况 | average case | 只有概率模型明确时使用。 |
| 渐近记号 | asymptotic notation | `O(n)` 等记号保持数学排版。 |
| 边界行为 | boundary behavior | 具体描述空、越界、溢出等情况。 |

## Rust 与内存模型

| 中文 | English | 使用说明 |
|---|---|---|
| 所有权 | ownership | Rust 语境使用此词，不写 possession。 |
| 借用 | borrowing | 名词；动词按句意使用 borrow。 |
| 借用检查器 | borrow checker |  |
| 生命周期 | lifetime | Rust 生命周期标注写作 lifetime annotation。 |
| 可变 / 不可变 | mutable / immutable | 如 mutable reference、immutable borrow。 |
| 引用 | reference | Rust 的 `&T` / `&mut T`；不要与指针混用。 |
| 指针 | pointer | 原始指针称 raw pointer。 |
| 原始内存操作 | raw memory operation |  |
| 未初始化 | uninitialized | uninitialized memory / slot。 |
| 已初始化 | initialized | initialized value / element。 |
| 分配 | allocation | 动词 allocate；释放用 deallocation 或 deallocate。 |
| 缓冲区 | buffer |  |
| 容量 | capacity | 容器可容纳的元素数，不等同于长度。 |
| 长度 | length | 泛称；Rust API `len` 可在代码语境中保留 `len`。 |
| 逻辑长度 | logical length | 与已分配容量区分。 |
| 析构 / 销毁值 | drop / destroy a value | Rust 行为优先用 `drop`；析构函数称 destructor，`Drop` trait 原样保留。 |
| 移动 | move | Rust 所有权语境；避免用 transfer 代替语言层面的 move。 |
| 克隆 | clone | Rust `Clone` trait 原样保留。 |
| 未定义行为 | undefined behavior (UB) | 首次给出全称和缩写。 |
| 不安全代码块 | unsafe block | `unsafe` 关键字保留代码格式。 |
| 零大小类型 | zero-sized type (ZST) | 首次给出全称和缩写。 |

## 容器与操作

| 中文 | English | 使用说明 |
|---|---|---|
| 序列 | sequence | 抽象的有序元素集合。 |
| 动态数组 | dynamic array | 不称 growable array，除非句中强调可增长特性。 |
| 向量 | vector | 讲解通用概念时使用；项目类型 `Vector<T>` 保持原名。 |
| 线性容器 | linear container |  |
| 链表 | linked list | 单链表 singly linked list；双向链表 doubly linked list。 |
| 节点 | node |  |
| 哈希表 | hash table | 具体项目类型名按代码保留，如 `HashMap`。 |
| 哈希函数 | hash function |  |
| 哈希冲突 | hash collision |  |
| 开放寻址 | open addressing |  |
| 链地址法 | separate chaining | 若章节采用其他专门术语，需在术语表记录。 |
| 树 / 二叉树 | tree / binary tree |  |
| 二叉搜索树 | binary search tree (BST) | 首次给出全称和缩写。 |
| 平衡树 | balanced tree |  |
| 红黑树 | red-black tree |  |
| B 树 / B+ 树 | B-tree / B+ tree | 保持连字符格式。 |
| 堆 | heap | 二叉堆 binary heap；不要和内存堆 heap-allocated memory 混淆。 |
| 优先队列 | priority queue |  |
| 图 | graph |  |
| 顶点 / 边 | vertex / edge | 代码 API 若命名为 node，可按具体语境区分。 |
| 有向 / 无向图 | directed / undirected graph |  |
| 邻接表 / 邻接矩阵 | adjacency list / adjacency matrix |  |
| 遍历 | traversal | 树和图的遍历；迭代器逐项访问可用 iteration。 |
| 迭代器 | iterator | Rust `Iterator` trait 保留原名。 |
| 迭代 | iteration |  |
| 消费迭代器 | consuming iterator | 首次解释其会取得并逐步移交元素所有权。 |
| 前缀 | prefix |  |
| 前缀和 | prefix sum |  |
| 区间 | range | 数组索引范围；避免与 interval 混用。 |
| 半开区间 | half-open range | `start..end` 包含起点、不包含终点。 |
| 并查集 | disjoint-set data structure | 也可称 union-find；首次写 `disjoint-set (union-find)`，后续统一用 disjoint set。 |
| 连通分量 | connected component | 图论语境。 |
| 路径压缩 | path compression |  |
| 单位元 | identity element | 代数运算语境；不要译成 unit element。 |
| 幺半群 | monoid | 首次解释为满足结合律且具有单位元的代数结构。 |
| 结合律 | associativity |  |
| 幂等 | idempotent | `combine(x, x) = x`。 |
| 懒传播 | lazy propagation | 线段树语境；lazy segment tree。 |
| 持久化数据结构 | persistent data structure | 指保留旧版本并允许共享结构，不要译成 durable。 |
| 误报率 | false-positive rate | Bloom filter 语境。 |

## 翻译风格

1. **面向学习者，准确优先。** 先说清楚结构解决什么问题，再介绍接口、状态不变量、操作过程和复杂度。不要逐句硬译中文语序；英文句子以清楚、直接为准。
2. **术语固定，首次解释。** 按上表统一译法。缩写首次出现时写出全称，例如 `binary search tree (BST)`；后文再用缩写。必要时在首次出现处用一句话解释概念。
3. **区分抽象概念与 Rust 名称。** 概念用普通英文，如 `vector`、`iterator`；项目类型、方法、trait、字段和模块名保留代码原样并使用反引号，如 `Vector<T>`、`push`、`Drop`、`src/linear/vector.rs`。
4. **不改写技术事实。** Rust 代码、API 名称、复杂度、边界条件、错误返回和实现限制必须与源码一致。不要为追求英文流畅而省略限定条件。
5. **明确复杂度含义。** 使用 `O(n)` 等标准记号；明确是 worst-case、amortized 还是 average-case。把“摊还 `O(1)`”写为 `amortized O(1)`，不能暗示每次操作都为常数时间。
6. **明确范围与索引约定。** 使用 `half-open range` 描述 `start..end`，清楚说明包含 `start`、不包含 `end`。数组下标从 0 开始时，直接写明 `zero-based indexing`。
7. **使用简洁的主动语态。** 优先用短句和主动语态；一个句子解释一个主要步骤。避免过长的名词堆叠、宣传语和不必要的拟人表达。
8. **标题使用 sentence case。** 标题首词及专有名词大写，例如 `How vector growth works`；类型名、Rust 关键字和缩写按原样大小写。
9. **代码与注释保持可运行、可读。** Rust 代码块不翻译或改动标识符；面向读者的注释可以翻译，但应保持示例可编译。用户界面文字、图注和 alt text 也要翻译。
10. **双语版本语义对齐。** 中英章节、表格、练习、图注和导航保持相同范围与顺序。英文可重组句子，但不得新增或删减关键解释；每章更新后同步核对术语和交叉引用。

## 排版约定

- API 与代码标识符使用反引号；独立公式和复杂度使用数学格式或反引号，全文保持一致。
- 泛型和类型签名按 Rust 写法保留，例如 `Vector<T>`、`Option<&T>`。
- 缩写、项目类型、章节标题中采用同一种大小写；标准 Rust 名称如 `Vec<T>`、`HashMap`、`Iterator`、`Drop` 不翻译。
- 图表标题、图注、替代文本、警示框标题、目录标题和搜索相关页面文字都属于需要翻译的教材界面内容。
- 示例中的数值、标识符和 API 语义可以保持不变；解释性注释和面向读者的输出文字应翻译。
