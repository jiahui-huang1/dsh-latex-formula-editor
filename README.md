# DSH LaTeX 公式编辑器

简体中文 · [English](README.en.md)

[![npm](https://img.shields.io/npm/v/dsh-latex-formula-editor.svg)](https://www.npmjs.com/package/dsh-latex-formula-editor)
[![topic](https://img.shields.io/badge/topic-dsh--plugin-0e7490.svg)](https://github.com/topics/dsh-plugin)

一个免费开源、可离线使用的 LaTeX 公式编辑器，挂在 DeepSeek Harness Web UI 的**左侧栏**（图标 `Σ`）。
交互参考 [latexlive.com](https://www.latexlive.com/)，但**全部在自己的机器上运行**：数学渲染用随包分发的
MathJax，PDF 解析用随包分发的 PDF.js，没有账号、没有额度、也不会上传（除了你自己配置的识别后端）。

- 侧栏入口 → 主面板，五个视图：**编辑器 / 图片识别 / 文档识别 / 收藏夹 / 帮助**
- LaTeX 实时渲染（MathJax 3.2.2，SVG 输出，离线）
- 界面缩放默认 **125%**（设置 → 界面缩放可在 100%–200% 之间切换）
- 浅色 / 深色主题一键切换（默认跟随系统），简体中文 / 繁體中文 / English 三语
- 公式可直接复制为图片（背景跟随预览表面：白底 / 深色 / 透明），或导出为可离线打开的 HTML（内联矢量公式）
- 导出条分五组：复制图片 / 输出图片 / 输出代码 / 输出文档 / 转义
- 支持把 `.tex` / `.txt` 文件直接拖进编辑区导入

![编辑器](docs/img/editor.png)

## 功能

### 快捷工具

输入区上方是 10 张磁贴：**常用符号 / 希腊字母 / 分数微分 / 根式角标 / 极限对数 / 三角函数 / 积分运算 / 大型运算 / 括号取整 / 数组矩阵**。

- 磁贴图标是按分类实时排版的代表公式，不是图片
- 悬停磁贴在正下方 **4px** 处展开该分类的符号面板，并按数据里的分组分节（如希腊字母 → 小写字母 30 / 大写字母 11），移开自动收拢
- 面板里每个符号右上角有 ☆，点一下收藏到收藏夹，点击符号本身插入到光标处
- 磁贴行支持**滚轮横向滚动**（竖向滚轮自动转成横向），最右侧磁贴可滚到

![快捷工具](docs/img/hover.png)

### 公式模板

10 张模板磁贴：**代数 / 几何 / 不等式 / 积分 / 矩阵 / 三角 / 统计 / 数列 / 物理 / 化学**，悬停展开后整条插入现成模板（求根公式、余弦定理、均值不等式、二项式定理、方差、等比数列求和、薛定谔方程、化学方程式等）。

![公式模板](docs/img/templates.png)

### 格式工具

磁贴行下方用分隔线隔开的独立一行，8 个等宽图标按钮（62px）：

| 按钮 | 说明 |
| --- | --- |
| 颜色 | 调色盘图标 + 取色器，选色即把选中文字包进 `\textcolor{#hex}{…}` |
| 字体 | 正体 / 加粗 / 斜体 / 下划线 / 无衬线 / 黑板粗体 / 手写体 / 德文尖角体，下拉里每项用该字体真实渲染 |
| 字号 | 极小 → 巨无霸九档，下拉里每项用该字号真实渲染 |
| 环境 | align / aligned / gathered / cases / split / array / eqnarray，以及「无环境」（拆掉最外层环境）；选中即包 `\begin{…}…\end{…}` |
| 清空 | 清空源码区 |
| 撤销 | 撤销上一步（连续输入 400ms 合并为一步，最多 120 步；`Ctrl/Cmd+Z` 等效） |
| 重做 | 重做被撤销的修改（`Ctrl/Cmd+Shift+Z` 等效；一旦重新输入，重做记录即清空） |
| 导入 | 读取 `.tex` / `.txt`；也可以直接把文件拖到编辑区 |
| 收藏 | 把当前公式存进收藏夹 |

有选中文字就包裹选中内容，没有则插入空壳并把光标放进去。

拖放导入只接受 `.tex` / `.txt`（或 `text/plain`），其他类型会提示并不改动正文。文件编码自动识别：UTF-8（含 BOM）、UTF-16（BOM）与 GBK/GB18030 都能正确读入，中文注释不会变成乱码。导入整篇论文时只取正文：`\documentclass`、`\usepackage`、`\begin{document}…\end{document}` 外壳与 `\section`、`\label`、`\cite`、`\includegraphics` 等排版命令会自动剥离，不会再报 `Unknown environment 'document'`。

超过 20,000 字符的长文档会自动切到「纯文本」模式：逐键高亮与自动排版暂停（否则会卡住界面），预览区显示「渲染整篇（可能较慢）」按钮，点一下才排版；导出与复制始终基于全部源码。若一次自动排版超过 800 毫秒（约 1–2 万字符就会发生），之后的编辑也会自动进入这个暂停模式并在工具行提示「自动预览已暂停」，需要时手动渲染；把内容缩到 12,000 字符以下会自动恢复逐键预览。

在编辑器里按 `Ctrl/Cmd+V` 粘贴截图，会直接识别并把 LaTeX 插入光标处（识别过程在工具行显示进度，失败可重试或转「图片识别」页）；粘贴纯文本、富文本不受影响。

本地存储写满时（长公式加上历史快照可能占满浏览器配额），保存会先自动压缩「最近编辑」历史再重试；仍存不下会明确提示「本地存储已满」，不再静默丢弃修改。日常建议导出备份重要公式。

### 收藏夹

顶部第五个页签，每条收藏是一张卡片：

- **标题**（从磁贴收藏时取磁贴名称，其余默认取公式前 24 个字符，空则为「未命名公式」；点击即可改名）、**收藏时间**、**渲染结果**、**LaTeX 源码**（点击即复制）
- **插入 / 复制 / 删除** 三个按钮
- 顶部搜索框可按**标题或源码**检索
- 数量上限默认 **10**，在 设置 → 收藏夹上限 调整（1–50）；超出时会移除最旧的一条并在右下角明确提示

![收藏夹](docs/img/favourites.png)

### 输出区域

导出条在预览区顶部，五个控件：

| 菜单 | 选项 |
| --- | --- |
| 复制图片 | 把公式以 PNG 写入剪贴板，可直接粘进 Word / PPT / 聊天窗口；背景跟随预览表面（白底 / 深色 / 透明） |
| 输出图片 | SVG / PNG / JPG（3× 倍率） |
| 输出代码 | LaTeX、AsciiMath、Typst、SVG Code、HTML 行内、HTML 独立、MathML（二级：MathML / mml: / m: / attr:）、OMML |
| 输出文档 | Word (.docx)、LaTeX (.tex)、Markdown (.md)、HTML (.html) |
| 转义 | 反斜杠转义、`$…$`、`$$…$$`、`\(…\)`、`\[…\]`、JSON 字符串 |

`HTML (.html)` 生成单个离线文件：公式以矢量 SVG 内联，附折叠的 LaTeX 源码，不含脚本和外部依赖，双击即可用任意浏览器打开，适合发给没装 DSH 或本插件的人。

AsciiMath / Typst 由内置 TeX 解析器真实转换，OMML 由 MathML DOM 转换为 Word 公式结构，不是直接复制 LaTeX。

- 多行环境：`align` / `aligned` / `gather` / `split` 转成 Typst 的对齐点 `&` 与换行 `\`，可原样编译；AsciiMath 没有对齐语法，逐行用 ` ; ` 连接并在遇到未支持环境时提示
- 输出代码里的 MathML 是二级菜单：0 个、`mml:`、`m:`、`attr:` 四种前缀形态，均为可解析的 XML

- 结构公式：分数、上下标、根式（含 `\sqrt[n]{}`）、积分/求和上下限、矩阵都按语义写入 OMML，Word 里是可继续编辑的公式对象；`pmatrix` / `bmatrix` / `vmatrix` / `matrix` 会生成 Word 原生矩阵并带对应括号
- 多行环境：`align` / `gather` / `aligned` / `cases` 在 Word 里写成多行公式（自动去掉 MathJax 的公式编号列），不会再退化成一行 LaTeX 源码
- 「复制图片」走浏览器剪贴板 API，首次使用可能弹出授权；被拒绝时会给出提示而不是静默失败
- 复制图片的底色跟随预览表面：白底得到不透明白底 PNG、深色得到深底 PNG（适合深色 PPT / 聊天）、透明得到透明 PNG
- Markdown 导出统一包成单层 `$$ … $$`；源码本身已带 `$…$` / `$$…$$` / `\[…\]` 时会先去掉外层定界符，避免嵌套
- 公式编号：开启后多行环境（`align` / `gather` 等）整块只标一个号，`\tag{…}` 原样保留；关闭时不出现任何自动编号
- 矩阵、`cases`、`aligned` 在 Typst 侧有对应写法（`mat(...)`、`cases(...)`、按 `&` 对齐），`\mathbb` / `\mathcal` / `\mathfrak` 等字体命令会转成 `bb()` / `cal()` / `frak()`；关系符与集合符按 Typst 真实写法转（`\neq`→`eq.not`、`\subset`→`subset`、`\setminus`→`without`、`\cap`→`inter`、`\ddot`→`dot.double(...)`），无法识别的命令转成引号文本、按直立文字显示（不再拼接成非法标识符）；Typst 输出已用 typst 0.15.1 逐条编译验证（内置符号表 109 项 + 74 条语料全部通过）
- AsciiMath 表达力有限：`aligned` / `gather` 这类对齐环境按行用 ` ; ` 拼接，`cases` 输出 `{:(值, 条件),(值, 条件):}` 分段形式，`\substack` / `\boxed` / `\tag` 等只保留内容；未完全转换时会提示「以下环境未完全转换」，便于你自行判断

预览画布底色随主题自动切换：浅色主题白底、深色主题黑底（透明 / 白底 / 深色仍可手动覆盖）。

### 识别

- **图片识别**：拖拽、粘贴或选择图片，调用你配置的模型识别为 LaTeX 并插入编辑器；识别结果自动写入「最近识别」（保留最近 10 条，刷新或切页签都不丢），可点选载回、复制、发送到编辑器、单条删除或清空
- **文档识别**：PDF 逐页渲染后识别，可挑页；完成后可**下载 Word(.docx) / LaTeX / Markdown**——Word 里的公式是 Office Math（Cambria Math）对象，分数/根式/上下标/矩阵都在，可在 Word 里直接编辑；切换页签不会打断识别，识别记录默认永久保存，可在设置里限定天数并手动清空。历史记录支持**查看**（按页只读弹窗）和**发送到编辑器**，不必重新下载或重新识别

![文档识别](docs/img/doc-ocr.png)

### 界面

- 默认 **125%** 缩放，100%–200% 可调；窄面板自动进入紧凑布局（页签换行、图标化动作、面板内滚动）
- 浅色 / 深色主题滑块（太阳 / 月亮图标），默认跟随系统
- 语言菜单：简体中文 / 繁體中文 / English，繁体由简体词表实时转换

![设置](docs/img/settings.png)

## 安装

本插件通过**本地目录**挂载到 DSH profile（`link:` 依赖），也可以从 npm 安装：

```bash
# 方式一：本地目录
git clone https://github.com/jiahui-huang1/dsh-latex-formula-editor.git
pnpm dsh plugin add ./dsh-latex-formula-editor

# 方式二：npm 包
pnpm dsh plugin add dsh-latex-formula-editor
```

安装后在 DSH 左侧栏启用 **公式编辑器**（入口 id `latex-editor`）。修改插件后重启 DSH 即可生效。

## 目录结构

```
index.js                 Host 半：静态资源路由、识别接口、设置持久化、latex_formula 工具
client.js                客户端入口：注册侧栏入口（sidebar.panellist）与主面板（main）
lib/
 ├─ 00-core.js           命名空间、i18n、设置存储、UI 原子组件、图标
 ├─ 10-latex.js          符号表 / 模板 / 解析器 / 源码工具（纯逻辑）
 ├─ 20-render.js         MathJax 渲染、图片/代码/文档导出、PDF 生成
 ├─ 30-visual.js         旧版符号面板 / 模板面板 / 结构树（新面板见 35-tiles）
 ├─ 35-tiles.js          快捷工具与公式模板磁贴、收藏夹
 ├─ 40-recognition.js    识别后端（Harness 模型 / OpenAI 兼容端点）
 ├─ 45-convert.js        TeX → AsciiMath / Typst、MathML → OMML
 ├─ 50-app.js            主界面：编辑器、预览、导出、历史
 ├─ 56-recognition-panels.js  图片识别与文档识别界面
 ├─ 60-settings-help.js  设置面板与帮助页
 └─ 90-skin.js           企业简洁风皮肤与主题变量
vendor/                  MathJax 3.2.2 与 PDF.js（随包分发）
```

## 设置

- **编辑器**：界面缩放（默认 125%）、源码字号、自动换行、公式编号（多行环境整块一个号）、收藏夹上限
- **识别**：`auto` 优先用 Harness 模型；也可填 OpenAI 兼容端点（URL / 模型 / Key）
- 渲染与导出完全离线，只有识别会把图片发给你配置的后端
- 设置保存在本机 `<DSH_HOME>/latex-editor/settings.json`；端点 Key 也写入该文件（明文），共享机器上请留空

## 兼容性

- DSH ≥ 1.0（Cordis 插件规范：`dsh.bundle.patch` + `dsh.client`）
- 浏览器侧没有构建步骤，MathJax 与 PDF.js 已随插件内置

## 许可

MIT
