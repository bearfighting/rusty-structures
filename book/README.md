<a id="chinese"></a>

# 教材构建与维护 / Textbook Build and Maintenance

[English](#english)

本目录包含以 Quarto Book 编写的数据结构教材。中文稿是 `book/` 根目录下的源文件，英文稿位于 `book/en/`。两种语言采用相同章节结构，HTML 页面顶部提供语言切换。

## 教材目标与组织

教材围绕 Rust 实现讲解数据结构的接口、核心不变量、操作过程、边界行为与复杂度。章节代码示例应能与仓库实现对应，重要 API 和行为以 Rustdoc 与源码为准。

- `*.qmd`：中文教材源文件
- `en/*.qmd`：英文译本源文件
- `assets/`：共享的 SVG 等图示资源；中文原图放在此目录，英文图示对应版本放在 `assets/en/`
- `TRANSLATION_GLOSSARY.md`：术语译法和翻译风格约定
- `_quarto.yml`、`en/_quarto.yml`：两种语言各自的 Quarto 配置
- `site-index.html`、`language-switch.html`：双语站点入口和页面语言切换

## 环境要求

- 安装 [Quarto CLI](https://quarto.org/docs/get-started/)，用于预览和构建 HTML。
- 若要从中文教材导出 PDF：Typst 格式使用 Quarto 自带的 Typst 工具；`pdf` 格式使用 LuaLaTeX。当前 PDF 配置要求系统中有 Noto CJK 字体，其他环境可能需要安装字体或修改 `book/_quarto.yml`。
- Rust 示例属于本仓库的 Cargo workspace；运行相关综合示例需要 Rust stable 工具链。

## 预览单个语言版本

在仓库根目录运行：

```sh
quarto preview book
quarto preview book/en
```

这适合编辑和检查单个版本。预览完整双语入口与语言切换时，按下一节先生成合并站点。

## 构建并预览完整双语 HTML 站点

在仓库根目录执行以下命令：

```sh
quarto render book --to html
quarto render book/en --to html
mkdir -p book/_site/en
cp -a book/en/_site/. book/_site/en/
mkdir -p book/_site/assets
cp -a book/assets/. book/_site/assets/
cp book/site-index.html book/_site/index.html
python3 -m http.server --directory book/_site 8000
```

然后打开 <http://localhost:8000/>。中文版本位于 `/zh/`，英文版本位于 `/en/`。必须通过本地静态服务器访问合并站点，以便浏览器按站点路径解析链接和资源。

## 导出 PDF

当前中文教材配置了 Typst 和 LuaLaTeX 两种 PDF 输出。在仓库根目录运行：

```sh
quarto render book --to typst
quarto render book --to pdf
```

双语 HTML 部署流程不依赖 PDF 输出。英文稿目前配置的是 HTML 格式。

## 教材示例与内容维护

- 修改 API 或实现后，检查中英文对应章节、接口表、复杂度、边界行为及示例是否仍然准确。
- 尽可能从源码/Rustdoc 示例和 `iterator-lab/` 综合练习中复用可运行的 Rust 用法；从仓库根目录运行 `cargo run -p iterator-lab`。
- 同步维护中英文章节结构，并按 [术语表](TRANSLATION_GLOSSARY.md) 使用统一译法和风格。
- 图示优先保存为可编辑 SVG；共享图示放在 `assets/`，以便两种语言页面复用。
- 若图示包含中文文字，为英文版提供 `assets/en/` 对应图并更新英文 `.qmd` 引用；中英文图需保持相同信息和结构。
- `_site/` 和 `en/_site/` 是构建产物，不手工编辑或提交生成页面。

## 自动构建与发布

`.github/workflows/publish-book.yml` 在教材、相关 Rust 源码、Cargo 配置或工作流文件变更推送到 `main` 时，构建中英文 HTML、汇总共享资源并发布到 GitHub Pages。也可以通过 GitHub Actions 页面手动运行 `Publish Quarto book` 工作流。

---

<a id="english"></a>

# Textbook Build and Maintenance

[简体中文](#chinese)

This directory contains a data structures textbook written with Quarto Book. The Chinese sources live at the root of `book/`; the English edition is in `book/en/`. Both editions use the same chapter structure, and HTML pages include a language switch at the top.

## Goals and organization

The textbook explains data structure interfaces, core invariants, operations, edge cases, and complexity through Rust implementations. Code examples should correspond to the repository implementation; use the Rustdoc and source code as the authority for API behavior.

- `*.qmd`: Chinese textbook sources
- `en/*.qmd`: English edition sources
- `assets/`: shared SVG and other diagrams; Chinese originals live here, with English counterparts in `assets/en/`
- `TRANSLATION_GLOSSARY.md`: terminology and translation style
- `_quarto.yml`, `en/_quarto.yml`: Quarto configuration for each language
- `site-index.html`, `language-switch.html`: bilingual site entry point and page language switch

## Requirements

- Install the [Quarto CLI](https://quarto.org/docs/get-started/) to preview and render HTML.
- To export PDF from the Chinese edition: the Typst format uses Quarto's bundled Typst tool; the `pdf` format uses LuaLaTeX. The current PDF configuration requires Noto CJK fonts. Other systems may need to install the fonts or adjust `book/_quarto.yml`.
- Rust stable is required to run the integrated examples in this Cargo workspace.

## Preview one language

Run from the repository root:

```sh
quarto preview book
quarto preview book/en
```

This is useful while editing one edition. To check the bilingual landing page and language switch, build the combined site as described below.

## Build and preview the complete bilingual HTML site

Run these commands from the repository root:

```sh
quarto render book --to html
quarto render book/en --to html
mkdir -p book/_site/en
cp -a book/en/_site/. book/_site/en/
mkdir -p book/_site/assets
cp -a book/assets/. book/_site/assets/
cp book/site-index.html book/_site/index.html
python3 -m http.server --directory book/_site 8000
```

Then open <http://localhost:8000/>. The Chinese edition is at `/zh/` and the English edition is at `/en/`. Serve the combined site locally so the browser resolves site routes and assets as it does after deployment.

## Export PDF

The Chinese edition currently has Typst and LuaLaTeX PDF output configured. Run from the repository root:

```sh
quarto render book --to typst
quarto render book --to pdf
```

The bilingual HTML deployment does not depend on PDF output. The English edition is currently configured for HTML.

## Examples and content maintenance

- When an API or implementation changes, review the corresponding chapters in both languages, including API tables, complexity, edge cases, and examples.
- Reuse runnable usage patterns from source/Rustdoc examples and the integrated exercises in `iterator-lab/` where possible. Run them from the repository root with `cargo run -p iterator-lab`.
- Keep the Chinese and English chapter structures in sync, following the [glossary](TRANSLATION_GLOSSARY.md) for consistent terminology and style.
- Prefer editable SVG diagrams; put shared diagrams in `assets/` so both editions can use them.
- If a diagram contains Chinese text, provide its English counterpart in `assets/en/` and update the English `.qmd` reference; keep the information and structure aligned across both versions.
- `_site/` and `en/_site/` are build outputs. Do not edit generated pages by hand or commit them.

## Automated build and publishing

`.github/workflows/publish-book.yml` builds both HTML editions, gathers shared assets, and publishes them to GitHub Pages when textbook sources, related Rust code, Cargo configuration, or the workflow changes on `main`. You can also run the `Publish Quarto book` workflow manually from GitHub Actions.
