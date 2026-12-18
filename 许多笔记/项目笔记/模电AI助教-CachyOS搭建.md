---
date: 2026-11-23
tags: [指南, 项目, opencode]
---

# 模电 AI 助教：CachyOS 搭建

> [!info] 这篇是什么
> 这是 [模电 AI 助教：系统设计](../项目笔记/模电AI助教-系统设计.md) 的落地操作篇。只讲三件事：**在 CachyOS 上装什么、怎么把 PDF 变成能查的资料、第一天怎么跑**。
>
> 所有命令都在 CachyOS 的普通用户下执行；需要 `sudo` 的地方会单独标出。不要用 `sudo pip`。

## 一、先建项目仓库

在 GitHub 上建一个**私有仓库** `Analog_Study`，然后放到这个位置：

```bash
mkdir -p ~/SomeThingFunny/Analog_Study
cd ~/SomeThingFunny/Analog_Study
git init
```

如果你已经在 GitHub 建好了仓库，也可以直接 clone：

```bash
cd ~/SomeThingFunny
git clone git@github.com:<你的用户名>/Analog_Study.git
```

> [!note] 和 Obsidian 的关系
> 这个仓库只放代码、脚本、资料和生成结果。Obsidian 笔记仍在 `~/SomeThingFunny/projects/obsidian/`，两边不要混。

## 二、装系统包

```bash
sudo pacman -S --needed poppler tesseract tesseract-data-chi_sim tesseract-data-eng \
  ocrmypdf imagemagick ripgrep jq uv ngspice
```

逐个是干什么的：

| 包 | 用途 |
|---|---|
| `poppler` | 提供 `pdftotext`、`pdfinfo`、`pdftoppm`，处理文字版 PDF |
| `tesseract` + `tesseract-data-chi_sim` | 中文 OCR；扫描件认字用 |
| `ocrmypdf` | 给扫描 PDF 套一层可搜索文字，Plan B |
| `imagemagick` | 裁图、转格式、简单修图 |
| `ripgrep` | 快速在文本里找词 |
| `jq` | 处理 JSON，以后调 API 或看配置用 |
| `uv` | 建 Python 环境、装包，比系统 pip 干净 |
| `ngspice` | 电路仿真，后面验算用 |

验证：

```bash
pdftotext -v
tesseract --list-langs | grep chi_sim
ngspice --version
uv --version
```

如果 `chi_sim` 没出现，说明中文语言包没装上，回到上一条命令补 `tesseract-data-chi_sim`。

## 三、建 Python 环境

```bash
cd ~/SomeThingFunny/Analog_Study
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -U pymupdf rank-bm25 jieba sympy numpy matplotlib pandas
```

| 包 | 用途 |
|---|---|
| `pymupdf` | 读 PDF、取文字、渲染页面图片 |
| `rank-bm25` + `jieba` | 中文关键词查书，像书末索引 |
| `sympy` | 公式推导、方程求解、数值复核 |
| `numpy` + `matplotlib` | 算频率响应、画图 |
| `pandas` | 读题库 CSV、做统计 |

> [!tip] 以后每次开工
> 进项目目录后先 `source .venv/bin/activate`。如果忘了，`python` 会用到系统环境，包可能找不到。

## 四、判断教材 PDF 是哪种

先跑三条命令：

```bash
pdfinfo raw/教材.pdf | head -20
pdftotext -layout -f 1 -l 5 raw/教材.pdf - | head -60
pdffonts raw/教材.pdf | head
```

怎么判断：

| 现象 | 结论 | 下一步 |
|---|---|---|
| 能读出正常中文，段落完整 | 有文字层 | 用 `pdftotext`，最快 |
| 输出空白，或全是乱码/方框 | 扫描件 | 用 MinerU 或 OCRmyPDF |
| 文字有，但公式变成一串怪字符 | 文字层不可靠 | 正文用 `pdftotext`，公式多的章节用 MinerU |

> [!warning] 不要凭感觉
> 先看前 5 页不够，最好抽 **正文中间一页** 和 **公式多的一页** 各看一次。教材前几页可能是封面/目录，判断会失真。

## 五、文字版：pdftotext

按页码抽一章：

```bash
pdftotext -layout -f 45 -l 78 raw/教材.pdf build/ch03.txt
```

- `-f 45`：从 PDF 第 45 页开始；
- `-l 78`：到第 78 页结束；
- `-layout`：尽量保留原来的排版，表格和公式位置不容易全乱。

抽完先看开头和结尾：

```bash
head -40 build/ch03.txt
tail -40 build/ch03.txt
```

如果页码对不上，记下「PDF 页码」和「书上印刷页码」的差值；后面引用时用书上页码，方便你翻实体书/平板。

## 六、扫描件 / 公式多：MinerU

MinerU 4.x 用 `uv` 装：

```bash
uv pip install -U "mineru>=4.0,<5"
```

先看机器适合哪一档：

```bash
mineru-kit hardware detect --json
```

转换指定页码：

```bash
mineru-kit parse raw/教材.pdf -o build/ch03.md \
  --tier standard --ocr-mode ocr --pages 45-78
```

- `--tier standard`：精度和速度平衡；第一次会下载模型，可能等一会儿。
- `--ocr-mode ocr`：扫描件用；如果 PDF 本身有文字层，可以用 `--ocr-mode txt` 跳过 OCR。
- `--pages 45-78`：只转这一章，不要一上来转整本。

如果只是文字层、想快速抽：

```bash
mineru-kit parse raw/教材.pdf -o build/ch03.md \
  --tier flash --ocr-mode txt --pages 45-78
```

> [!tip] 先转 3 章
> 按真题权重最高的 3 章先转。转完马上用一道真题验证；不要等整本书转完才第一次使用。

## 七、Plan B：OCRmyPDF

MinerU 装不上、或者某几页识别太差时：

```bash
ocrmypdf -l chi_sim+eng --deskew --clean --rotate-pages \
  raw/教材.pdf build/教材-ocr.pdf
pdftotext -layout build/教材-ocr.pdf build/教材.txt
```

- `--deskew`：自动摆正扫描歪页；
- `--clean`：先清理噪点再 OCR；
- `--rotate-pages`：自动转正横倒的页。

如果 PDF 已经有文字层，加 `--skip-text`，避免重复 OCR：

```bash
ocrmypdf -l chi_sim+eng --skip-text raw/教材.pdf build/教材-ocr.pdf
```

公式仍然乱的地方，不硬修：保留页面图片，让 AI 引用「翻到 p.78」，你对照原书。

## 八、第一天怎么跑

### Day 1（2-3 小时）

1. 判断教材 PDF 类型；有文字层就 `pdftotext`，没有就 MinerU 只转 3 个高权重章节。
2. 选 1 套最近的真题，人工拆题 + AI 标注，建 `exams/question_bank.csv`。
3. 写 `COURSE.md` + `AGENTS.md`。
4. 建 3 个命令：`/ae-concept`、`/ae-drill`、`/ae-mistake`。
5. 拿一道真实做错的题跑一遍：尝试 → 提示 → 归因 → 卡片 → 复习日期。

> [!success] 第一天验收
> 如果你用起来没有比直接翻书更快，就砍功能；不要继续加架构。

### Day 2

- 把剩下的真题全部入库；
- `blueprint.py` 生成章节权重和模板频率；
- 加 `/ae-exam`、`/ae-mock`、`/ae-week`；
- 用蓝图决定接下来两周的模电复习顺序。

### 周末（可选）

- `sim/` 建 6 个 ngspice 模板：共射、共集、差分、反相/同相运放、整流滤波；
- `verify.py` 接 `sympy`；
- `worksheets/` 生成空白练习页，给平板批注。

### 暂时不要做

- 全量 OCR 整本书；
- 向量数据库；
- 微调；
- Web UI；
- 多代理 swarm；
- 自动写作业。

## 九、验证清单

装完、转完后逐条打勾：

- [ ] `pdftotext -v` 有输出；
- [ ] `tesseract --list-langs` 能看到 `chi_sim`；
- [ ] `ngspice --version` 有输出；
- [ ] `uv --version` 有输出；
- [ ] `.venv` 能激活，`python -c "import sympy"` 不报错；
- [ ] 教材任意一章能抽出正常中文；
- [ ] 抽出的文本里能看到页码标记；
- [ ] 至少 1 页电路图保留了原页图片；
- [ ] 1 套真题已经拆成题目表；
- [ ] 1 道真实错题跑通了完整流程。

## 十、常见问题

| 现象 | 可能原因 | 怎么办 |
|---|---|---|
| `pdftotext` 输出空白 | 扫描件，没有文字层 | 走 MinerU 或 OCRmyPDF |
| 中文全是乱码 | 字体编码问题/扫描件 | 先 OCR，再抽文字 |
| MinerU 第一次很慢 | 正在下载模型 | 等它下完；下次会快 |
| MinerU 内存不够 | 一次转太多页 | 用 `--pages` 分章转 |
| `chi_sim` 找不到 | 没装中文语言包 | `sudo pacman -S tesseract-data-chi_sim` |
| 公式识别错 | OCR 对下标/希腊字母不稳 | 保留原页图片，人工核对 |
| 页码对不上 | PDF 页码 ≠ 书上页码 | 记录差值，引用时用书上页码 |

## 相关

- [模电 AI 助教：系统设计](../项目笔记/模电AI助教-系统设计.md)
- [OpenCode 配置](../myCachy_Manual/软件/OpenCode%20配置.md)
- [更新策略与缓存](../myCachy_Manual/包管理/更新策略与缓存.md)
- [somezhishi](../somezhishi.md)
