# mdddd
convert md2html

Markdown 转 HTML 命令行工具：基于 marked 渲染，highlight.js 自动代码高亮，输出带完整 `<head>`（标题、样式、高亮脚本引用）的 HTML 文件。

## Install
```bash
(sudo) npm install mdddd -g
```

私有源安装：

```bash
npm install git+ssh://git@git.vvcat.cn:private-module/mdddd.git -g
# 或
npm install git+ssh://git@github.com:mapleincode/mdddd.git -g
```

## Usage

```bash
mdddd --help
```

基本用法：

```bash
mdddd <file.md> [htmlPath]
```

- `<file.md>`：待转换的 Markdown 文件（扩展名必须为 `.md`，否则报错）。
- `[htmlPath]`：输出目录，默认当前目录 `./`；输出文件名为 `<原文件名>.html`。

示例：

```bash
mdddd README.md                 # 生成 ./README.html
mdddd doc/note.md ./dist        # 生成 ./dist/note.html
mdddd note.md -t '我的笔记'      # 自定义 HTML <title>（默认取文件名）
```

### 选项

| 选项 | 说明 | 默认值 |
| --- | --- | --- |
| `-j, --highlight_js_path <value>` | 页面引用的 highlight.js 脚本路径 | `/js/highlight.mini.js` |
| `-c, --highlight_css_path <value>` | 代码高亮样式表路径 | `/css/highlight-default.css` |
| `-m, --markdown_css_path <value>` | Markdown 正文样式表路径 | `/css/md-style.css` |
| `-t, --title <value>` | HTML 标题 | Markdown 文件名 |
| `-V, --version` | 查看版本 | |

默认引用路径为站点绝对路径，可按部署位置用上述选项覆盖。仓库 `src/` 目录自带配套静态资源，可拷贝到站点相应位置：

- `src/js/highlight.mini.js`
- `src/styles/hightlight-default.css`（高亮样式）
- `src/styles/md-style.css`（正文样式）

## 渲染说明

- 使用 `marked`（v4.x）解析 Markdown，代码块经 `highlight.js` 的 `highlightAuto` 自动识别语言并高亮。
- 输出页面在加载时执行 `hljs.initHighlightingOnLoad()`。
- 输入文件不存在或为目录时会抛出错误。

## 作为模块使用

包入口为 CLI（`bin: mdddd`），内部渲染函数可自行引用：

```js
const marked = require('mdddd/lib/marked');
const html = marked('# hello\n\nworld');
```

## 依赖

async、commander、marked（^4.3.0）、highlight.js。