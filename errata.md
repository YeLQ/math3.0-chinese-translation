# 勘误与修订记录（errata）

本文件记录依据读者在 GitHub Issues 中提出的意见所作的全部修订。修订同时反映在：

- mhb PDF / EPUB（v0.1.54-zh-cn，2026-12-28 重新构建）
- 官方规范网页版（`mhb site pages` 生成、`mhb site build --check` 全部通过的阅读器）
- 知识库 PreTeXt 教材

## 2026-12-28 修订（对应 Issues #1-#8）

### 概念链接术语英汉混排（Issues #1、#2、#3，并推广到全卷）

- 原因：译文把 `[[concept|English display]]` 的显示文本保留了英文。
- 处理：按术语注册表统一改为中文术语（共修复 440 处概念链接显示文本，覆盖 S1、S4、S7、S9、S10、S11、S12、S14、S15、S17、S18、S19、S22、S23、S24 及 A1）；概念链接统一呈现为「中文术语（Sxx §x.x）」样式。

### 各章「参考文献」导读评语仍是英文（Issue #4）

- 为 S1、S15、F1、S16、S18、S24 六卷的 233 条文献导读评语补译中文（新增 `i18n/zh-cn/refs.yaml`，构建 zh-CN 时以中文评语替换英文 `note`）。
- 作者、书名、期刊、DOI 等书目信息保留原文；中文评语紧随条目之后。

### 栏目名与页码、序数写法统一（Issue #5）

- 全部 27 卷统一：Notes → **注记**，Summary → **小结**，Exercises → **习题**（含书签、目录、网页标题）。
- 正文/习题答案中形如 `p. 15`、`pp. 249 to 252` 的页码引用改为「第 15 页」式中文写法（PDF 与网页）。
- 版本序数残留（`第2nd 版`、`第3rd 版`）统一为「第 2 版」「第 3 版」。
- S18 第 3 章标题（含 PDF 书签）中的 `sqrt2` 改为 `√2`。
- 章节与节的自动引用改为中文格式：「第 2 章」「第 2.1 节」「附录 A」（替代「章 2」「节 2.1」）。

### 跨卷术语与同卷变体统一（Issue #6）

- F1《证明》：素数 → **质数**，图像 → **图象**，序列 → **数列**（正文、图标签与概念注册表同步）。
- S1《认识 100 以内的数》：凑成十的数对 → **凑十对**。
- 新增 [`术语表.md`](术语表.md)：按 27 卷汇总 1330 条英文→中文术语及首次出现位置，供后续翻译与维护使用。

### 小勘误（Issue #7）

| 卷 | 修订 |
|---|---|
| S1 | 「钮扣」→「纽扣」；「空心粉」→「通心粉」；引用中的 `Gelman 和Gallistel` 间距改为 `Gelman 和 Gallistel` |
| S1 | 图内人名标签「兰」统一为「小兰」（图注与正文一致） |
| S15 | 图 7.1(b) 标签「补上角上的：」补为「补上角上的小块：」；「假根」→「增根」（2 处）；「公式里面坐着数」→「公式里坐着数」 |
| S24 | 「从第 4 章的章 4，你需要椭圆」→「从第 4 章，你需要椭圆」；「从章 2 中你需要节 2.1 的」→「从第 2 章中你需要第 2.1 节的」 |
| S18 | 见上：第 3 章书签与标题改为「2 的 √2 次方是多少？实数指数」 |

### 维护层面的改进（Issue #8）

- 新增 [`LICENSE`](LICENSE)：CC BY-NC-SA 4.0 许可全文，并写明原作者 Duc-Tam Nguyen、译者叶卢庆、基于原书 v0.1.54。
- 新增 [`术语表.md`](术语表.md) 与本文件 `errata.md`。
- 在生成/发布流程中加入术语与体例自检：素数、图像（F1）、注释/练习等栏目变体、英文序数残留、`p. N` 残留、概念链接中纯英文显示文本均会在重建前被检查。

### 图内文字英文残留（网页版）修订

- 将图标签中残留的英文人名与词语统一译为中文：S3/S8/S9/S10/S11/S13/S14/S18/S20/S21/S22/A1 共 12 卷（Lan→小兰、Ben→本、Kim→金、Mai→迈、Leo→利奥、Ana→安娜、Tom→汤姆、Mia→米娅、Sam→萨姆、Chris→克里斯、Cara→卡拉、Cleo→克莱奥、Chen→陈、Dara→达拉、Eli→伊莱、Tia→蒂亚、Bao→小鲍、Minh→明、Chi→奇、Dan→丹、Eva→伊娃；TAXI→出租车；min→分钟；ppb→十亿分之一；Book title→《对数算术》；Householder→豪斯霍尔德、Lagrange→拉格朗日、Hilbert→希尔伯特、PCA→主成分分析、Solve→求解、setosa/versicolor/virginica→山鸢尾/变色鸢尾/维吉尼亚鸢尾）。数学符号、几何点名、Lean 词法与代码标识符保留原样。
- 正文中残留的英文人名（S14、S20、S21、S23）同步改为中文。
- 重新绘制受影响卷的中文图并重建 PDF/EPUB；网页版已同步。
- 官方规范网页版迁移至 https://yelq.github.io/math3-zh-cn/ ；每册首页加入重建后 PDF / EPUB 的下载按钮；去掉页面上的「此译文为草稿，审校者尚未审阅」提示。

## 2026-12-29 学校卷（S1-S24）与全局审校优化（Gemini 4 Neon (High)）

本轮对全部 24 册学校卷（S1-S24）逐卷通读中文译文（仅在疑难或逻辑存疑处对照英文原稿），重点消除翻译腔与欧化语序、修正误译与歧义、统一术语与人物译名、补全缺失文献导读评语并修复构建工具链问题。共优化学校卷源码 2,128 个文件（各分块报告修改合计 2071 文件次），全部 24 册均重新通过 `style_check`（0 issues）、`refs_check`（missing 0）、`mhb check`（含网页，0 faults / 0 warnings）、`mhb build --no-cache`（PDF + EPUB）、`check_pdf_cjk`（0 NUL / Missing character 0）、PreTeXt docprep（ALL CHECKS PASSED）、知识库导入与 `m3_webcheck` 编号核对（仅保留前置图 `0.N vs N` 已知差异）。

### 全局修订与工具链改进（覆盖全部 35 卷源码）

- **跨卷概念注册表补全与冠名术语统一**：在 `concepts/N.yaml` 补全 6 个缺失 `zh-CN` 译名（凸集、首次积分、梯度、黑塞矩阵、超平面、算子范数）；在 `concepts/A.yaml`/`S.yaml` 将 12 个冠名术语统一为中文（乔列斯基分解、瑞利商、格拉姆-施密特正交化过程、豪斯霍尔德反射、傅里叶系数、弗罗贝尼乌斯范数、马尔可夫链、拉普拉斯矩阵、里斯表示、离散傅里叶变换、伯恩赛德引理、邦费罗尼校正），并同步对应 home 粗体与概念链接。
- **修复 PreTeXt 网页裸概念链接英文回退**：修复 `m3_doc.py` 的 `_get_concept_zh()`（原引用未定义变量导致知识库 PreTeXt 网页 816 处 `==slug==` 回退英文），改为无 PyYAML 依赖正则解析（缓存 1,952 条中文概念）；学校卷重建后 24 册均为 0 处英文裸概念残留。
- **补全学校卷参考文献中文评语**：补译 S2-S14、S17、S19-S23 缺失的 154 条文献导读中文评语（`i18n/zh-cn/refs.yaml` 由 874 条增至 1,028 条），全部 24 册学校卷 `refs_check` missing=0；并将 `oconnor2003zg`、`oconnor2014cav` 中 FandolSong 缺字「暅」（U+6685）改写为常用汉字表述以通过 PDF 构建。
- **图标签与术语修正**：修复 A1、A2、D1、D2、N2、P1、S3、S9、S11、S13、S20 共 11 卷图标签 sidecar 中的英文残留与多余汉字空格（如 `Leo/Kim/Ben/Sam/Minh` 汉化、`\text{mirror}`→`\text{镜面}`、`Strassen`→`施特拉森`、`Wilkinson`→`威尔金森`、`Rosenbrock`→`罗森布罗克`、前置图 `第 III 部分`→`第三部分` 等）并 `mhb figs --force` 重画中文图；修复 N2 卷第 12 章「角度场」→「角场」。
- **版权页审校署名与网页版提示清理**：`credits.yaml` 新增可选字段 `polished_by`，`mhb/latex.py`、`m3_doc.py` 与 `mhb_edit_sync.py` 动态渲染「审校优化：Gemini 4 Neon (High)」（目前仅标注已完成的学校卷 S1-S24）；`m3_doc.py` 与 `m3_check_template.py` 统一 GitHub URL 为 `https://github.com/YeLQ`；`math3_web_sync.py` 写入个人主页与 `docs/` 的所有 HTML 前自动移除残留 `i18n-note` 与 `vol-note`（「PDF 和 EPUB 将随下一版本发布。」）提示。

- **仓库更名与网页版去重**：原仓库 `YeLQ/math3.0-chinese-translation` 更名为 `YeLQ/math3-zh-cn`，移除个人主页 `YeLQ.github.io/math3-zh-cn/` 的重复网页副本，改为由本仓库 `docs/`（扁平 `/math3-zh-cn/` 路径）统一提供在线阅读入口 `https://yelq.github.io/math3-zh-cn/`（既有推广链接继续有效）。

### 学校卷 S1-S24 代表性勘误与润色摘要

| 卷 | 代表性修订（原译 -> 优化后 / 主要问题） |
|---|---|
| S1 | 00-front/02-for-parents.md: “十 三” -> “十三”（清除中文字符间多余空格）；03-which-has-more/04-first-second-third.md: “在第三之后，大多数序数词以‘th’结尾。” -> “汉语里，序数词就是在数词前面加上‘第’。（英语里从第四开始，大多数序数词以‘th’结尾。）”（本地化英语语法表述）；04-make-ten / 05-adding / 06-subtracting: “筹码”/“计数器”/“计数块” -> 统一为“计数片”（修正“一张计数器”量词错误与跨章译名不统一） |
| S2 | 00-front/01-reading-this-book.md: 错别字 “一一步一步地” -> “一步一步地”，并润色列表项与句式。；01-hundreds-tens-ones/02-three-places.md: 勘误英式读法直译 “在一些国家，人们不说‘和’字，而是直接说‘二百四十六’” -> “在英语里，有些国家读作 ‘two hundred and forty-six’，有些国家省去 ‘and’......中文里直接读作 ‘二百四十六’”，同时将 “百的个数/十的个数/一的个数” 优化为 “几个百/几个十/几个一”。；04-carrying/02-ten-ones-make-a-ten.md 与 05-break-a-ten/02-not-enough-ones.md: 消除欧化动宾用法 “你**进位**了一个十” / “你就**借位**了一个十”，在逐字保留受保护术语的同时改为 “这就是**进位**（向十位进一）” / “这种做法叫做**借位**（向十位借一个十）”。 |
| S3 | 01-equal-groups/04-one-and-zero.md 等多章：统一“计数器”为“计数物”（原译混淆了算盘式计数器与纽扣/豆子等学具），与卷首“手边要准备的东西”一致。；04-turn-around / 05-more-tables / 06-sharing-fairly：将生硬直译“乘法表的 100 个事实 / 算式家族的四个事实”优化为“100 道算式 / 四道算式”，更符合中小学生数学表达习惯。；05-more-tables/index.md 与 summary.md：“把 4 的乘法表求得为 2 的乘法表的加倍”优化为“把 2 的乘法表加倍，得出 4 的乘法表”；“四是二的加倍”优化为“乘 4 就是乘 2 再加倍”。 |
| S4 | 02-reading-big-numbers/04-grp-four.md: 清除多余空格“用日语写作 三百四万五百” -> “用日语写作三百四万五百”。；11-estimate-then-compute/01-est4-sums.md: 修复重复字“现在在纸上列竖式相加” -> “现在用纸笔列竖式相加”。；11-estimate-then-compute/03-est4-quotients.md: 修复错别字“然后用精确的商用检验” -> “然后用精确的商检验”。 |
| S5 | 05-same-denominator/exercises.md: "把 7/8 写成两个八分之一的和" -> "把 7/8 写成两个分母为 8 的分数之和" (原译数学含义错误，经英文源核实为 sum of two eighths)；03-equivalent/notes.md: "中国成书了一部数学问题集《九章算术》" -> "中国编成了一部数学问题集《九章算术》" (修正动宾搭配病句)；00-front/01-using-this-book.md 与 01/02/07/08 章 index.md: 全卷体例统一，目录说明 "说一说" -> "讨论一下"（与各章标题一致），4 处 "学习之前" -> "开始之前" |
| S6 | 01-02 章多处: 译名“兰” -> “小兰”（共统一 27 处，与全卷其余章节一致）；04-adding-subtracting-decimals/exercises.md: “写出相应的加法和和。” -> “写出相应的加法算式和它的和。”；02-decimal-places/01-thousandths.md: “347 个千分位”、“六十四千分之一” -> “347 个千分之一”、“千分之六十四” |
| S7 | 04-folding-and-turning/01-symm-fold.md：修正错字“越过错过去” -> “越过直线”；04-folding-and-turning/exercises.md：修正病句“画得在一页纸上” -> “能画在一页纸上”；05-perimeter/exercises.md：删除重复疑问词“为什么本得到 10 m，而正确答案为什么是 20 m？” -> “为什么本得到 10 m，而正确答案是 20 m？” |
| S8 | 02-growing-patterns/05-grw-tenth-step.md：每一行也长了两倍 -> 每一行也是原来的两倍长（修正倍数歧义）；09-which-graph/exercises.md：植物 C 真的有植物 A 那么高吗？ -> 植物 C 的高度真的是植物 A 的那么多倍吗？（修正误译）；09-which-graph/04-wgr-tricks.md 与 solutions.md：高 2 倍 / 宽 3 倍、高 3 倍 / 大 4 倍 -> 高度是原来的 2 倍 / 宽度和高度都是原来的 3 倍 / 是原来的 4 倍大（消除中文倍数表达歧义） |
| S9 | 06-percent/02-percent-fraction-decimal.md：严重数学误译修正，原文“move the digits two places to the right of the point”被误译为“把小数点向右移动两位”，已改为“把小数点向左移动两位”；02-equal-ratios/01-same-mix.md：例题 ex:eqr-test 项顺序误倒，原译“每 4 升蓝色配 6 升白色。$15 : 10$ 的配比颜色相同吗？”与第 1 步 $15 \div 6 = 2.5$ 冲突，已按英文源修正为“每 6 升白色配 4 升蓝色。白色与蓝色之比为 $15 : 10$ 的配比颜色相同吗？”；06-percent/index.md 与 08-simple-interest/02-interest-formula.md：消除简报第 2 节全部 3 处括号包裹概念链接（改为“第 1 章的 [[part-to-whole-ratio／部分与整体的比]] 和第 5 章的 [[double-number-line]]”及“利息的 [[ratio]]，等于这两个时间的比”） |
| S10 | 04-subtracting-integers/02-adding-the-opposite.md:9：误译“小数”（small numbers）-> “较小的数”（原：“数轴上的移动对于小数很管用。”-> 改：“数轴上的移动对较小的数很管用。”）；07-prime-factorization/04-using-the-factorization.md:72：误译“小数”（small number）-> “较小的数”（原：“用一个小数检验”-> 改：“用一个较小的数检验”）；01-below-zero/01-04：统一残留英文步骤标记 Step 1./2./3./4. -> 第 1 步。/第 2 步。/第 3 步。/第 4 步。；06-dividing-integers 的“第 1 步：”与 07-prime-factorization 的“第一步。”亦统一为“第 1 步。” |
| S11 | 02-writing-expressions 全章: 将所有残留英文 Step 1./2./3./4. 统一改为 第 1 步。/第 2 步。 等，并清理 04/07 章中的 步骤 1. 以保持全卷格式一致；02-writing-expressions/01-from-words-to-symbols.md: 分数后面的“of”表示“乘” -> 表达“一个数的几分之几”时用“乘”；并修正无对应词的“要留意那个小词‘是’”；09-word-problems/03-numbers-and-shapes.md: 修正重复字“连续整数整数” -> “连续整数” |
| S12 | 01-angles-and-parallels/04-apl-parallel-angles.md: “本说基本事实也可以由...” 补充引号与冒号为 “本说：“基本事实也可以由...”” 以消除歧义；02-triangle-angle-sum/02-asum-proof.md: “所以它们 [[complementary-angles／互余角]]” 补全缺字为 “所以它们是 [[complementary-angles／互余角]]”；04-slides-flips-turns/02-mov-slides.md: 公式内 “\text{向右, 且}” 半角逗号改为全角逗号 “\text{向右，且}” |
| S13 | 03-mean-median-mode/index.md：修正 average 误译，原译中三人均说“平均数是 25/15/10”，改为“平均水平是 25/15/10”，消除与 mean（平均数）的数学概念混淆；08-experiments/solutions.md（exr:frq-fair）：修正 doubt 反向误译，“有充分的理由怀疑这枚骰子是均匀的”改为“有充分的理由怀疑这枚骰子是否均匀”；05-box-plots/02-box-draw.md：修正“箱内在中位数处有一条横线”为“箱内在中位数处有一条横穿箱体的线”，与水平箱线图图形方向一致 |
| S14 | 01-rules-tables-graphs/02-fn-steps.md、03-fn-graphs.md、exercises.md、solutions.md：修复 m3_finalize 检出的缺失行内公式，如“在 $x$ 从 0 到 5 时” -> “在 $x = 0$ 到 5 时”、“为 $d$ 从 0 到 5 列表” -> “为 $d = 0$ 到 5 列表”。；01-rules-tables-graphs/solutions.md：exr:fn-leo“即向前一步：$5 - 2 = 3$”误写方向 -> “即往回退一步：$5 - 2 = 3$”。；02-how-steep/02-slp-same-slope.md、04-slp-reading.md：消除交叉引用前重复名词，“如图 @fig:slp-similar 所示” -> “如 @fig:slp-similar 所示”、“如图 @fig:slp-draw 所示” -> “如 @fig:slp-draw 所示”。 |
| S15 | 02-square-roots/01-surd-roots.md 与 05-surd-equations.md 及 exercises/solutions: 直角三角形术语“长边/短边”统一修正为“斜边/直角边”（含“体对角线”表述）；05-factoring/index.md 与 06-zero-product/index.md: 章节标题与各自 chapter.yaml 对齐（“因式分解：把乘法倒过来”改为“因式分解：乘法的逆运算”；“积何时为零？”改为“乘积何时为零？”）；00-front 与 01至06 章 notes.md: 统一参考书作者译名为“盖尔范德与沈”“鲁斯奇克”“雅各布斯”“小平邦彦”，并统一各章小节标题（“## 预备知识”“## 学习目标”“## 讨论”“项目：”） |
| S16 | 02-congruent-triangles/index.md: 错别字修正，“其余的情形容学生自己阅读”改为“其余的情形让学生自己阅读”；03-parallels-and-angle-sum/exercises.md: 重复词修正，“用两列证明证明凸四边形”改为“用两列形式证明凸四边形”；02-congruent-triangles/solutions.md: 重复字修正，“两条边相交处的 $Q$ 处的角”改为“两条边相交的顶点 $Q$ 处的角” |
| S17 | 01-function-machine/05-dom-range.md: “平方可能添入不真的解” -> “平方可能引入增根”；“这是假的” -> “这不成立”；“把 $f(x) = y$ 对 $x$ 求解” -> “在方程 $f(x) = y$ 中解出 $x$”；02-moving-graphs/01-tr-up-down.md、02-tr-left-right.md、05-tr-combine.md: 修复 m3_finalize 检出的 3 处行内公式与英文源不一致问题（补齐 $x^2 - 4x + k = (x - 2)^2 - 4 + k$、$x + 4 = x - (-4)$ 与点 $(p, q)$），并统一补齐平移表述中的“个单位”；01-function-machine 至 06-inverse 各章 notes.md: 统一文献作者译名（如 Gelfand/格尔凡德 -> 盖尔范德，Rusczyk/鲁西奇克/鲁什奇克 -> 鲁希奇克，日本十年级教材 -> 这本日本高一教材）及小节标题（后续去向/延伸/后续应用/与后文的联系 -> 后续内容，其他参考书 -> 其他书籍） |
| S18 | 03-real-exponents/notes.md:11 牛顿记号方向译反勘误：“把 $a^{1/2}$ 写作 $\sqrt{a}$，把 $a^{-1}$ 写作 $\frac{1}{a}$” -> “把 $\sqrt{a}$ 写作 $a^{1/2}$，把 $\frac{1}{a}$ 写作 $a^{-1}$”（已核对英文原文确认）。；07-logarithms/05-logd-estimate.md:56 术语误用勘误：“真数有无限多位永不循环的小数” -> “精确值的小数部分有无限多位且永不循环”（避免与对数定义中的“真数”混淆）。；01-doubling/01-dbl-chessboard.md:15 修复括号包裹概念链接：“因为 $2^0 = 1$（[[zero-exponent]]）” -> “因为按[[zero-exponent]]的定义有 $2^0 = 1$”。 |
| S19 | 03-heights-distances/01-hgt-elevation.md 与 04-hgt-space.md: 消除引用重复名词 “看图 @fig:hgt-elevation (a)” -> “看 @fig:hgt-elevation (a)”，“看图 @fig:hgt-space” -> “看 @fig:hgt-space”；03-heights-distances/03-hgt-bearings.md: 修正重复字 “以北或以以南多远” -> “以北或以南多远”；03-heights-distances/solutions.md: 勘误 “从顶到底的直线” -> “从一座灯塔顶端到另一座灯塔顶端的直线” |
| S20 | 05-geometric-sums/05-gsm-how-long.md：数学语义修正，“债务首先增长为自身的 $i$ 倍” -> “债务首先增加自身金额的 $i$ 倍”。；05-geometric-sums/index.md：目标表述修正，“求年金的现值” -> “求年金的价值”（与 03-gsm-savings 终值内容对应）。；06-sigma-notation/05-sig-telescoping.md：错别字修正，“把我们带从起点 $b_1$ 带到终点 $b_{n+1}$” -> “把我们从起点 $b_1$ 带到终点 $b_{n+1}$”；“第四次高斯” -> “第四次证明高斯公式”。 |
| S21 | 01-multiplication-principle/01-mpr-lists.md: “小梅” -> “迈”；表格内半角逗号“白色, 黑色” -> “白色，黑色”；英文引号 -> 中文弯引号“...”（此处已用中文引号）；01-multiplication-principle/02-mpr-product.md 与 solutions.md: 清理人物译名旁多余空格（“迈 的”“汤姆 说”）；解答中“队长/副队长”与题目“班长/副班长”统一；02-lining-up/notes.md 与 06-complements-inclusion-exclusion/solutions.md, notes.md: “素数” -> “质数”，“互素” -> “互质” |
| S22 | 01-studies-experiments/exercises.md & solutions.md: 按规范将调查问卷示例及解答中的“您”统一改为“你”；01-studies-experiments/02-sty-random.md: “每个组成样本的概率相同”存在断句歧义 -> “每一组成为样本的概率相同，因此 M 进入样本的概率是”；02-distributions/index.md: 概念链接后重复词语“分类数据 数据 / 对称数据 数据” -> 删去多余“数据” |
| S23 | 04-lines/solutions.md:28 严重误译修正：原译 `不平行。方向向量平行` 与题干“是否相交”矛盾 -> `不相交。方向向量平行`；05-space/01-three-axes.md:62 机器直译修正：原译 `上面的长方体展示了证明助手 Lean...` -> `上面的方框展示了证明助手 Lean...`；06-square-minus-one/03-arithmetic.md:21/53/68 引用空格修复：`@fig:cx-product-grid所示`、`@eq:cx-sum和 @eq:cx-product以及`、`@fig:cx-powers的` 补齐空格 |
| S24 | 01-twelve-functions/index.md: 「本章是有目的的复习」(预扫描“的的”) -> 「本章是一次有针对性的复习」；01-twelve-functions/solutions.md 及 02-new-from-old/solutions.md: 标题「自我检测」「自我检验」-> 统一为「自我检查」(与前言及第 3 至 6 章一致)；02-new-from-old/05-nfo-domain-hunt.md: 「对对数要求 $x > 0$」-> 「要求对数的真数 $x > 0$」 |

## 2026-12-29 大学卷与基础卷审校优化（Gemini 4 Neon (High)）

按每册闭环方式逐本审校、构建（含版权页审校署名与 `check_pdf_cjk` 0 NUL）、刷新 PreTeXt、更新官方网页版并推送。

| 卷 | 代表性修订（原译 -> 优化后 / 主要问题） |
|---|---|
| F1 | 审校 128 个文件（3/3 分块通过），refs_check missing 0，raw ==slug== 0，修复 42 页插图旧缓存导致的 613 个 `▯` 缺字（`mhb figs --lang zh-CN --volume F1 --force` 重画 48 张中文插图，0 NUL）。代表性修订：`02-quantifiers/02-for-all-there-exists.md` 修正简写方向写反；`02-quantifiers/01-predicates.md` 「这种集合称为集合」->「这种汇集称为集合」；`02-quantifiers/06-quantifiers-in-lean.md` 「开篇的主牌」->「本章开篇所说的万能卡」；`02-quantifiers/exercises.md` 批量规范 34 处句末半角句号 `$.` -> `$。`；`08-integers/summary.md` 消除同语反复；`09-primes-congruences/exercises.md` Zagier 证明题「不动的点」->「非不动点」；`10-cardinality/solutions.md` 「五个有序对 {1, 10}」->「五个无序对 {1, 10}」、统一「鸽巢」；`12-lean-proofs/05-finding-lemmas.md` 清除零宽空格 U+200B；另发现英文源稿笔误：`08-integers/05-bezout.md:23` 处 $\gcd(5,3)=1=5\cdot 2+3\cdot(-1)$ 实为 7（应为 $-3$），按公式保护规则暂保留源式待上游勘误。 |
| T1 | 审校 143 个文件（3/3 分块通过），refs_check 107/107 missing 0，raw ==slug== 0，check_pdf_cjk 0 NUL。代表性修订：清零全部 10 处公式 `\text{...}` 残留英文（`03-quadratic-residues/02-qres-euler.md:14` 勒让德符号定义与 `05-arithmetic-functions/01-arf-functions.md` 莫比乌斯函数定义各 5 处，保持 `\text{}` 个数与位置不变）；`05-arithmetic-functions/02-arf-multiplicative.md` 补全漏译谓语「也是积性函数」（so is）；`08-pell/02-pell-composition.md` 修正数学表述错误（「不小于 1」->「大于 1」）；`08-pell/03-pell-from-cf.md` 统一二次无理数「既约」->「约化」；`11-primality-factoring/exercises.md` 修复错别字「对方素数」->「对素数」；全卷统一「贝祖等式」（含 4 处「裴蜀恒等式」对齐 `F1` 与 `concepts/F.yaml`）、「可逆元群」「大步小步法」「自测」「莱默」及多位数学家译名（恩格尔、班格、布克、萨瑟兰、米哈伊列斯库等）。 |
| A3 | 审校 125 个文件（3/3 分块通过），refs_check 47/47 missing 0，raw ==slug== 0，check_pdf_cjk 0 NUL，未发现新增原书笔误。代表性修订：清零全部 3 处公式 `\text{...}` 残留英文（`11-free-groups/01-pres-words.md:39`）；全卷统一残留英文数学家冠名（伯恩赛德、凯莱、拉格朗日、柯西、弗罗贝尼乌斯、冯·迪克、施赖尔、赫尔德、托德-考克斯特、托马斯/汤普森等）；`06-symmetric-alternating` 统一 80 余处「排列」->「置换」；`05-sylow` 统一「单位上三角矩阵」；`02-subgroups-cosets/03-cos-cayley-graphs.md:39` 错字「两个字生成元」->「两个生成元」；`04-group-actions/exercises.md:111` 消解歧义（「并集不等于整个 G」）；全卷 12 章统一「## 自我检查」「良定义」「第一同构定理」，规范 `n_3 \equiv 1 \pmod 3`、`n_7 \equiv 1 \pmod 7` 表述并润色算法伪代码。 |
| D2 | 审校 125 个文件（3/3 分块通过），refs_check 103/103 missing 0，raw ==slug== 0，check_pdf_cjk 0 NUL，未发现新增原书笔误。代表性修订：清零全部 9 处公式 `\text{...}` 残留英文；修复 `06-transfer-matrix/01-tfm-rational.md:58` 破损行内公式 `(\text{}n)` -> `(\text{更低次的 }n\text{ 项})`；修正 `11-coefficient-asymptotics/07-acf-partitions.md` 表格 `p(200)` 抄录错误 `3992999029388` -> `3972999029388`；`07-symbolic-method/exercises.md:107` 误译「第 1 章」->「本章」；`07-symbolic-method/03-smb-multiset.md` 多处 `up to x^N` 润色为「次数不超过 N 的各项上」；全卷 12 章统一「## 自测」（与前言一致），消除「N1 微积分的微积分」「每个 [n] 的每个排列」等重复字，统一弗罗贝尼乌斯、佩龙、克拉默、盖塞尔、麦克马洪、福阿塔、高德纳、波利亚、弗拉若莱、塞奇威克等译名。 |
| D1 | 审校 144 个文件（4/4 分块通过），refs_check 130/130 missing 0，raw ==slug== 0，check_pdf_cjk 0 NUL；v0.1.54 源稿 3 处过时卷号 `C2 Algorithms` 经核对上游 `main` 已改为 `D12 Algorithms`（故不重复提 issue），中译本均已修正为「D12 算法」。代表性修订：清零全部 5 处公式 `\text{...}` 残留英文（`12-matchings/06-tutte-theorem.md:14`、`16-asymptotics/01-measuring-cost.md:21`）；译完第 8 章全部 24 处未译英文块标题；`03-binomial/05-lattice-paths.md` 误译「回到原点」->「回到原来的点」；`07-generating-functions/07-gf-convergence.md:30` 「第 6 章」->「第 6 节」；`09-graphs/02-simple-graphs.md:47` `cubic` 「三正则」->「立方图」；`11-trees/04-minimum-spanning-trees.md` 与 `13-colorings-planar/01-vertex-colorings.md` 修复漏字；`16-asymptotics/notes.md:27` 修正 CLRS 作者译名（莱瑟森、李维斯特）；全卷统一「## 自查」「父结点/子结点」「迪克路」「十二重方式」及迪杰斯特拉、埃尔德什、伯恩赛德、波利亚等译名。 |
| P1 | 审校 149 个文件（5/5 分块通过），refs_check 92/92 missing 0，raw ==slug== 0，check_pdf_cjk 0 NUL；发现并向原书提交上游 Issue #3993 追评（`10-laws-of-large-numbers/index.md:19` 学习目标将收敛蕴含顺序误写为依概率->几乎必然->依分布，已在中文译本直接改正为几乎必然->依概率->依分布）。代表性修订：`05-discrete-distributions` 全章 139 处「分布律」统一为「分布」；`07-joint-distributions/01-jd-random-vectors.md` 补回 `\text{圆盘，半径为 }` 漏译词；`08-conditional-expectation/solutions.md` 修正「第一次正面之前的正面数」；`13-simulation/index.md` 纠正主宾倒置误译与「N2 第 11 章」引用；`00-front/01-p1-how-to-use.md` 错别字「落地」->「地板」；`13-simulation/06-sim-monte-carlo.md` 「减少一个因子」->「乘以因子」；全卷 13 章统一「## 自我检查」「均匀硬币/骰子」「指示函数」「可数可加性」「博雷尔-坎泰利引理」「贝里-埃森」「查普曼-柯尔莫哥洛夫」「斯特扎克」等译名。 |
| N4 | 审校 130 个文件（4/4 分块通过），refs_check 61/61 missing 0，raw ==slug== 0，check_pdf_cjk 0 NUL；发现并向原书提交上游 Issue #3993 追评 2 处（`01-first-order/exercises.md:88` 里卡蒂方程漏写参数 `$y'=a y^2+b t^m$`、`10-lyapunov/solutions.md:26` 对角线下标 `$2 a_i p_{ij}$`->`$2 a_i p_{ii}$`，均已在中文译本直接修正）。代表性修订：`06-series-solutions/01-frob-ordinary.md` 修复 `解析（[[analytic-function]]）` 为 `[[analytic-function|解析]]`；`05-variable-coefficients` 纠正「伴随矩阵/系统」->「友矩阵/友系统」；`04-dependence/01-dep-gronwall.md` 修复重复否定「并不不超过」；`04-dependence/07-dep-step-control.md:14` 保持行间公式 `I001` 骨架并顺畅语序；`10-lyapunov/solutions.md:20` 「不是负定的」->「非负」；`10-lyapunov/03-lyap-asymptotic.md:16` 「有非零下界」->「有远离 0 的负上界」；全卷 12 章统一「## 自我检查」及布彻、海雷尔、诺塞特、瓦纳、多尔曼德、普林斯、柯西-施瓦茨等译名。 |
| A2 | 审校 153 个文件（4/4 分块通过），refs_check 91/91 missing 0，raw ==slug== 0，check_pdf_cjk 0 NUL；发现并向原书提交上游 Issue #3993 追评 4 处（`01-fld-fields.md:106` `square matrix`、`10-forms/solutions.md:110` 反射情形前后写反、`08-cip-hermitian.md:89` 指代歧义、`10-forms/notes.md:11` 负号说明，均已在中文版直接处理）。代表性修订：`13-matrix-analysis/solutions.md` 修复 2 处漏译 `not` 导致的严重反义错误（「不是不可约的」）；`10-forms/notes.md:15` 误译「法向量」->「正态向量」；`01-vector-spaces` 与 `07-rational-form`（28 处）修正 `minor` 误译「余子式」->「子式」；`08-complex-inner-products/01-cip-hermitian.md:93` 消除共轭位置矛盾；`06-jordan-form/07-jor-functions.md:31` 修正递推误译；`09-spectral/05-spec-commuting.md:19` 补全残缺句；`14-numerical-linear-algebra/02-nla-stability.md` 「精确」->「准确」；全卷 14 章统一「## 自我检查」「秩-零度定理」「向后误差」及格拉姆-施密特、乔列斯基、豪斯霍尔德、弗罗贝尼乌斯、佩龙、瑞利、里斯、傅里叶、威尔金森等译名。 |

### 上游英文原书勘误同步（已提交 GitHub Issue #3993 并在中译本直接修正）

- 上游 Issue：https://github.com/tamnd/math3-handbook/issues/3993（已核对 `tamnd/math3-handbook` `main` HEAD 均仍存在）
- **`S2`** `05-break-a-ten/01-enough-ones.md:30`（英文源第 26 行）：`个位：$6 - 2 = 4$。` -> 已直接修正为 `个位：$6 - 3 = 3$。` 并重新编译发布。
- **`S22`** `02-distributions/notes.md:13`：英文源误写 `Chapter 5 describes the relation between two variables`，中译本已修正为 `第 6 章`（第 5 章为 z 分数，第 6 章为相关性）。
- **`F1`** `08-integers/05-bezout.md:22`（英文源第 18 行）：`$\gcd(5, 3) = 1 = 5 \cdot 2 + 3 \cdot (-1)$` -> 已直接修正为 `$\gcd(5, 3) = 1 = 5 \cdot 2 + 3 \cdot (-3)$` 并重新编译发布。

## 2026-12-30 大学卷三册审校优化（DeepSeek V4 Pro）

本轮按每册分块闭环方式审校剩余三册大学卷 A1、N1、N2（每块不超过 22 万字符，块内串行、卷间并行，每块通过 `style_check` 0 issues、`m3_finalize` 0 errors、`mhb check --no-web` 0 faults / 0 warnings 三连校验）。同时补全 A1 与 N1 缺失的 78 条参考文献中文导读评语（`i18n/zh-cn/refs.yaml` 由 1,028 条增至 1,106 条，三卷 `refs_check` missing 0），三卷 `credits.yaml` 增加审校署名 `polished_by: DeepSeek V4 Pro`，随后全部重新通过官方编译、PreTeXt 导入/导出、官方规范网页版更新并推送 PDF/EPUB。

| 卷 | 代表性修订（原译 -> 优化后 / 主要问题） |
|---|---|
| A1 | 审校 171 个文件（5/5 分块通过），修改 129 个文件；refs_check 73/73 missing 0（新增 39 条评语）。清零 302 项预扫描命中：2 处英文算法伪代码译为规范中文（`02-systems/02-elimination.md` 回代算法与 `12-symmetric/05-cholesky.md` Cholesky 分解：for->对、set->令、if ... stop:->若 ...，停止：、return->返回）；23 处公式 `\text{...}` 残留英文清零（保持 `\text` 个数与位置不变）；大量英文数学家冠名统一中文。修复 4 处初译遗留 m3_finalize ERR（`05-dimension/02-exchange.md`、`05-dimension/06-four-subspaces.md`、`06-linear-maps/01-maps-and-examples.md`、`13-svd/solutions.md`，均对照英文源逐字符恢复行内公式）。代表性修订：高斯-若尔当、克拉默、格拉姆-施密特、豪斯霍尔德、乔列斯基、瑞利、雅可比、埃卡特-扬、皮尔逊、霍特林、马尔可夫、拉普拉斯、凯莱-哈密顿、佩龙-弗罗贝尼乌斯等译名统一（历史注记首次引介与 Go 代码标识符保留英文）；「斜对称矩阵」->「反对称矩阵」、「校验子」->「伴随式」、「错切」->「剪切」；`14-data-pca/06-iris.md` 小写 iris 补中文说明「鸢尾花（iris）」；各章 notes 统一「后续内容」。 |
| N1 | 审校 204 个文件（4/4 分块通过），修改 61 个文件；refs_check 83/83 missing 0（新增 39 条评语）。清零 13 项预扫描命中（6 处公式 `\text{...}` 残留英文：`\text{a partition of}`->`\text{ 取遍 }`、`\text{when}`->`\text{当 }`、`\text{error}`->`\text{误差}` 等）。修复 12 处初译遗留 m3_finalize ERR（`03-completeness/03-cpl-subsequences.md` 波尔查诺-魏尔斯特拉斯证明漏 5 个 `$n$`；`07-derivative/solutions.md` 两个裸 `$0$`；`11-fundamental-theorem-calculus/05-ftc-substitution.md` 缺 `$\mathbb{R}$`；`12-techniques/exercises.md` 缺 `$\infty$` 等）。代表性修订：`12-techniques/05-tech-integral-test.md` 例题标题「幂级数与对数级数」->「幂的级数与对数级数」（原误把 p 级数译成幂级数）；`01-real-numbers/03-completeness-axiom.md`「任一界」->「任一下界」（量词漏译）；「希罗」->「海伦」；「望远镜相消/telescoping」统一为「裂项相消」；马青、马达瓦、韦吕勒、休恩、贝塞尔、皮卡-林德勒夫等译名统一；合法术语「调和和」保留；注记中现代作者名保留英文。 |
| N2 | 审校 184 个文件（5/5 分块通过），修改 59 个文件；refs_check 99/99 missing 0。清零 17 项预扫描命中（Frobenius->弗罗贝尼乌斯、Cauchy-Schwarz->柯西-施瓦茨、13 处公式 `\text{...}` 残留英文如 `\text{on}`->`\text{在 }`、`\text{on a neighbourhood of}` 等）。代表性修订：`00-front/01-n2-how-to-use.md`「角度场」->「角场」并理顺第 11/13/15 章归属表述；全卷 solutions.md 自测标题统一「## 自我检查」（消除「自我检验」「自测」变体）；「德·拉姆」->「德拉姆」、Genocchi->杰诺基；`16-differential-forms/index.md`「前置知识」->「预备知识」。 |

### 上游英文原书勘误追评（#3993）

- **A1** `07-determinants/02-three-rules.md:73`：二元域 $\mathbb{F}_2$ 的引用 `@sec:general-solution` 疑应为 `@sec:other-fields`（$\mathbb{F}_2$ 定义于 04-spaces/07）。译文按源保留引用。
- **N2** `00-front/01-n2-how-to-use.md:15`："The derivative of the book is a linear map" 中 "of the book" 疑为笔误（应为 of a map / in the book）；中文已按正确含义译出。
- **N1** `06-intervals/02-int-roots-fixed-points.md:7`："For large negative x, x³ is negative and again larger than the rest" 表述不严（应为绝对值大于其余各项之和）；中文已按数学含义译为「其绝对值同样大于其余各项之和」。
- **A1** `13-svd/solutions.md:21`："so no column of V is needed: both belong to positive singular values" 中 both 指代不清（指 V 的两个列），中文忠实保留。
- **N1** `05-continuity/06-cont-gallery.md:29`："Near any a other than these seven, all values are below ε" 对 q=5 的点 T=1/5 恰等于 ε，用词略宽；中文照译。

## 2027-01-01 新译五卷审校优化（Qwen 4 Max）

本轮对新译的五卷 A4、A5、A6、N3、N5（均由 DeepSeek V4 Pro 于 2027-01-01 初译）逐本全量通读审校：改通顺不通的中文、纠正误译、统一术语与体例、把参考文献英文评语中的人名统一为中文。每卷审校后在 `credits.yaml` 增加 `polished_by: Qwen 4 Max`，并重跑官方编译全流程（`style_check` 0、`refs_check` missing 0、`mhb check` ×2 0/0、`mhb build --no-cache`、`check_pdf_cjk` 0 NUL、`m3_docprep` ALL CHECKS PASSED、`m3_webcheck` 一致），PDF/EPUB 经 GitHub Releases 替换原文件、官方规范网页版更新推送。审校完一本即上传一本。

| 卷 | 代表性修订（原译 -> 优化后 / 主要问题） |
|---|---|
| A4 | 审校 140 个 md 文件（11 章 + 前言 + 附录，全量通读），refs_check 40/40 missing 0，check_pdf_cjk 0 NUL（412 页），mhb check ×2 0/0，m3_docprep ALL CHECKS PASSED（800 编号），m3_webcheck 801 查 800 一致（1 处前置图属已知）。代表性修订：修复 2 处漏译 not 的反义错误（`02-quotient-rings/solutions.md`「$m_T=x(x-1)$ 不可约」->「可约」、`04-factorization-domains/solutions.md`「5 不可约」->「5 不是不可约元」）；`06-irreducibility` 修正 units 误译「单位元」->「单位」、「永不可约」->「总是可约」、小结「恰有一个是平方」->「至少有一个」、「首二次」->「首一二次」；`03-domains-fractions`「so that」误译「即」->「从而」；`04-factorization-domains` inert 统一「惰性」；`08-modules` presentation 误译「展示」->「表示」；`10-canonical-forms` 清除 diagonal 英文残留->「对角」、「最小多项式」统一「极小多项式」、「有理形」统一「有理标准形」。全卷统一「单射/满射/当且仅当/求值/泛性质/单射同态/良定义/最大公因子/子模判别法/因式定理/高斯素数/第 N 章/工具箱/## 自我检查」及数学家译名（史密斯、卡普兰斯基、克努特、利德尔、尼德赖特、本-奥尔、莫茨金、坎波利、扎森豪斯、加纳、默比乌斯）；`refs.yaml` 评语人名中文化（brechenmacher2007/euler1770/garner1959/knuth1997/lang2002/lenstra2002）；恢复 5 处初译压缩的行内数学符号。`credits.yaml` 署名 `polished_by: Qwen 4 Max`。发现原著措辞笔误 1 处并提交上游 Issue #4105。 |
| A5 | 审校 145 个 md 文件（12 章 + 前言 + 附录，全量通读），refs_check 50/50 missing 0，check_pdf_cjk 0 NUL（429 页），mhb check ×2 0/0，m3_docprep ALL CHECKS PASSED（760 编号），m3_webcheck 760 查 759 一致（1 处前置图属已知）。代表性修订：修复多处漏译 not 的反义错误（`04-separability-normality/solutions.md`「$x^4+x^2+1$ 不可约」->「可约」、$x^p-t^p=(x-t)^p$「不可约」->「可约」、`f3-cubic`「有根 1 且不可约」->「有根 1，故可约」；`01-field-extensions/05-fext-compute.md` 算法「或 $m$ 不可约」->「或 $m$ 不是不可约的」；`07-cyclotomic/solutions.md`「任何情形下 $x^4+1$ 都不可约」->「都可约」，英文 In no case is irreducible）；`10-computing-galois-groups/07-cgal-inverse.md` 希尔伯特不可约定理「不可分且可分」->「不可约且可分」（irreducible 误译）；`04-separability-normality/summary.md`「非零常数多项式」->「非常数多项式」（nonconstant）；`03-ruler-compass/05`「面积之差小于一千万分之一」->「相对差」（one part in ten million 为相对误差）。全卷统一「单射/满射/当且仅当/单射同态/良定义/最大公因子/欧拉函数/艾森斯坦判别法/拉宾判别法/西罗/旺策尔/默比乌斯/3-轮换/斯图姆/有向集/2-进/## 自我检查」及译名（戈洛姆、戴曼和赖伊曼、克莱纳、蒂尼奥尔）；`11-algebraic-closure` 清除证明步骤标签残留的 `**` 加粗符号（I002）；恢复初译漏掉的行内数学符号（`01-field-extensions/05-fext-compute.md` 的 $x_k$、`03-ruler-compass/06-rcc-polygons.md` 的 $t>1$）。`refs.yaml` A5 评语修正：gauss1801「模质数」->「模素数」、「单位元之积」->「单位之积」，neukirch1999「第七章」->「第 7 章」，openai2026j「尚埃尔」->「沙努埃尔」。`credits.yaml` 署名 `polished_by: Qwen 4 Max`。发现原著笔误 1 处（`03-ruler-compass/notes.md` necessary 应为 sufficient），追评上游 Issue #4105。 |
| A6 | 审校 174 个 md 文件（14 章 + 前言 + 附录，全量通读），refs_check 72/72 missing 0，check_pdf_cjk 0 NUL（451 页），mhb check ×2 0/0，m3_docprep ALL CHECKS PASSED，m3_webcheck 932 查 931 一致（1 处前置图属已知）。代表性修订：commutant 误译「交换子」->「中心化子」（第 1/6/13 章，与 commutator「交换子」区分）；division ring「可除环/可除代数」->「除环」（第 1/9/10 章，division algebra 注册术语「可除代数」保留）；第 2 章「一对一/映上」->「单射/满射」；第 4 章 unit entry「含单位元的矩阵」->「含单位元素的矩阵」、configuration「构型」->「配置」、recurrent configuration「循环构型」->「常返配置」、Dhar->达尔、exponential partition「指数划分」->「指数分拆」；第 5/8 章「万有性质」->「泛性质」；第 8 章 telescoping「伸缩抵消」->「裂项相消」；第 9 章 Azumaya->东屋（与注记一致）；第 10 章 Maschke「马斯克」->「马施克」；第 13/14 章清除证明步骤标签残留的 `**` 加粗符号（I002）；第 14 章概念链接补中文显示（双模/原生成子/五引理）、directed family「定向子模族」->「有向子模族」；附录「蛇引理」->「蛇形引理」、resolution「预解」->「分解」。全卷统一「单射/满射/当且仅当/泛性质/最大公因子/除环/## 自我检查」。`refs.yaml` A6 评语修正：bass1968「第二章」->「第 2 章」、bourbaki1989「第三章」->「第 3 章」、frobenius1878「Cayley-Hamilton」->「凯莱-哈密顿」、「消去矩阵的最低次多项式」->「零化矩阵的极小多项式」。`credits.yaml` 署名 `polished_by: Qwen 4 Max`。本卷未发现原著错误。 |
| N3 | 审校 171 个 md 文件（14 章 + 前言 + 附录，全量通读），refs_check 113/113 missing 0，check_pdf_cjk 0 NUL（501 页），mhb check ×2 0/0，m3_docprep ALL CHECKS PASSED，m3_webcheck 1012 查 1011 一致（1 处前置图属已知）。代表性修订：定义句「当→若」贯穿全卷；第 3 章「有限制」->「有极限」（误译）、δ「属于」ε->「对应于」；第 8 章 telescoping「望远镜式收缩」->「裂项相消」、「闭向」->「收向」；第 10 章 totally bounded「完全有界」->「全有界」、sequentially compact「序列紧」->「列紧」；第 1/11/12/13 章补全概念链接中文显示（范数/零空间/全导数/雅可比矩阵/方向导数/C^1 类/弧长/可求长曲线/内容零/若尔当可测）；第 12 章 Thomas Stieltjes->斯蒂尔杰斯、Frigyes Riesz->里斯；第 13 章 Lebesgue->勒贝格、Volterra->沃尔泰拉；第 14 章 de la Vallée Poussin->德拉瓦莱普桑、Evgeny Remez->列梅兹、Lipót Fejér->费耶尔、Marshall Stone->斯通。全卷统一「介值定理」（4 处「中间值定理」）、「托梅」（8 处「托迈」）、「勒贝格判别法」（3 处「勒贝格准则」）、「斯蒂尔杰斯」（2 处「斯蒂尔切斯」）、「振荡」（「振幅」）、「导数满射的映射」、「## 自我检查」（10 处「## 自查」）；第 11 章注记直引号"可逆"->「可逆」。`refs.yaml` N3 评语修正 20 处（人名中文化与「第 N 章」空格：apostol1974/baire1899/borel1895/dieudonne1960/frechet1912/kantorovich1948/lebesgue1902/lindelof1894/oconnor2000u/ortega2000/peano1890/rudin1976/teschl2012）。`credits.yaml` 署名 `polished_by: Qwen 4 Max`。本卷未发现原著错误。 |
| N5 | 审校 170 个 md 文件（13 章 + 前言 + 附录，全量通读，5/5 分块通过），本会话修改 147 个文件、656 处；refs_check 79/79 missing 0，check_pdf_cjk 0 NUL（457 页），mhb check ×2 0/0，m3_docprep ALL CHECKS PASSED，m3_webcheck 1096 查 1095 一致（1 处前置图属已知）。代表性修订：纠正误译（positive sine「正的符号」->「正弦为正」、虚轴映到单位圆「去掉 1」的修饰对象修正、q 次单位根漏 q 补回）；系统性理顺翻译腔（about c 的圆盘/级数->「以…为心/在…处」约 120 处、fail->「不成立」、survives->「保留下来」、corners->「顶点」、界住->「给出…的界」、lives in->「定义在」、goes to->「映为/映到」、defect->「偏差」、unit roundoff->「单位舍入误差」）；大量「X 整/偶/奇/椭圆/实」谓语补全（是整函数/是偶函数/为实值等）；译名统一（zeta 函数->ζ 函数、theta->θ、黎曼假设->黎曼猜想、双重极点->二重极点、阿尔泽拉->阿泽拉、Hurwitz->胡尔维茨、前置知识->预备知识）；各章注记小标题统一「## 通向哪里」「## 其他书」、解答文件习题段统一「## 习题」；修回 5 处被拆开的行内公式 span（f=0、h=0、f_n↛f、Σ、r→∞）。`credits.yaml` 署名 `polished_by: Qwen 4 Max`。发现原著疑误 2 处，追评上游 Issue #3993（中译本忠实保留）。另按用户要求修复官方主页：补全 mhb 主页生成器 zh-CN 界面词条（学校卷/大学卷/阅读/语言等）、大学卷改按书系与系列内数字序号排列（F1、A1–A6、N1–N5、T1、D1–D2、P1）、「English」按钮改「英文原版」、更新过时简介。 |

### 上游英文原书勘误（已提交 GitHub Issue #4105）

- **A4** `04-factorization-domains/solutions.md:94`（`exr:ufd-lcm` 第 1 部分）：英文「since $c$ times a factor of $a/c$ is a factorization of $a$」中「a factor」应为「a factorization」（$c$ 乘以 $a/c$ 的一个分解才得到 $a$ 的分解）；中文已按正确数学含义译为「$c$ 乘以 $a/c$ 的一个分解是 $a$ 的一个分解」。Issue：https://github.com/tamnd/math3-handbook/issues/4105 。
- **A5** `03-ruler-compass/notes.md:9`：英文「He stated the condition of @thm:rcc-polygon-necessary and claimed it was also necessary」中末「necessary」应为「sufficient」。该定理（rcc-polygon-necessary）本身陈述的是可构造的必要条件，高斯声称的是其逆（充分性：次数为 2 的幂即可构造），故「also necessary」语义重复且有误；中文已译为「并声称它也是充分的」。追评于 Issue #4105。

### 上游英文原书勘误追评（N5，已提交 GitHub Issue #3993）

- **N5** `03-cauchy-theorem/exercises.md:75`（`exr:cint-lean` 第 2 部分）：英文「Use `circleIntegral.integral_sub_zpow_of_ne` to prove that $\oint_{C(c, R)} (z - c)^2 \, dz = 0$, with the exponent as an integer.」被积函数写死为 $(z-c)^2$，却又说「指数为整数」，且所引 Mathlib 引理针对一般整数幂 $n\ne -1$；疑应为 $(z-c)^n$（整数 $n\ne -1$）。中译本忠实保留。
- **N5** `06-residues/05-res-fourier.md:24`（`thm:res-jordan-lemma` 证明）：英文「The integrand is symmetric about $\theta = \frac{\pi}{2}$.」对一般 $f$，被积函数 $f(Re^{i\theta})e^{iaRe^{i\theta}}$ 并不关于 $\theta=\pi/2$ 对称，对称的是指数因子的模 $e^{-aR\sin\theta}$；估计本身正确，仅表述不精确。中译本忠实保留。
- 追评链接：https://github.com/tamnd/math3-handbook/issues/3993#issuecomment-8301068021 。

## 2027-01-02 N5 参考文献说明中文化（Qwen 4 Max）

- **背景**：网页版参考文献的说明文字此前直接渲染英文 refs 的 `note` 字段，中文评语（`i18n/zh-cn/refs.yaml`）只用于 PDF/EPUB，导致网页上参考文献说明仍为英文。
- **工具修正**：mhb `book.py` 增加译本注记覆盖——构建译本时以 `i18n/<lang>/refs.yaml` 的中文评语覆盖 refs 的英文 `note`，使网页版与 PDF/EPUB 一致显示中文说明（英文原版不受影响）。补丁副本存 `math3-source/patches/book.py`。
- **补译**：为 N5 被引的 `ahlfors1979`、`steinshakarchi2003`、`needham2023` 三书补中文评语；另补 25 条推荐书目中文评语（`conway1978`、`rudin1987`、`duren1983`、`pommerenke1992`、`garnettmarshall2005`、`ransford1995`、`hayman1964`、`boas1954`、`levin1980`、`levin1996`、`chandrasekharan1985`、`diamondshurman2005`、`koblitz1993`、`apostol1990`、`iwanieckowalski2004`、`davenport1967`、`montgomeryvaughan2006`、`titchmarsh1986`、`patterson1988`、`ivic1985`、`borweinbailey2004`、`marsdenhoffman1999`、`lang1999`、`titchmarsh1932`、`whittakerwatson2021`），供更新版书目的中文覆盖层使用。
- **标点修正**：中文评语上网页后暴露 4 处页码范围 en dash（`abel1827b` 160–190、`gauss1813b` 123–162、`picard1879` 745–747、`weierstrass1876` 77–124），按项目惯例改半角连字符，以通过官方站点检查（en dash 属禁用标点）。
- **发布**：全流程 `m3_pipeline N5 --web` 通过（style 0、refs 79/79、mhb check 0/0、docprep ALL CHECKS PASSED、webcheck 1096/1095、站点检查 0 faults）；Release v0.1.54 的 N5 PDF/EPUB 与网页已替换（网页 commit `7fa0f0339882`）。

## 2027-01-03 A6《模》全卷二次深度审校与升版 v0.1.98（Gemini 4 Neon (High)）

- **起因**：读者在阅读 14.5 节「环的森田不变量」时指出首句「环的一个性质是森田不变的，如果 $R \sim S$ 且 $R$ 具有该性质给出 $S$ 具有它。」生硬不通，由此对 A6 全卷重新展开通读审校。
- **审校范围与代表性修正**（174 个 md、15 个 yaml、23 个图标签 sidecar，共修改 173 个 md + `volume.yaml` + 3 个图标签 sidecar + `refs.yaml`）：
  - **第 13-14 章及附录（重点润色直译腔）**：`14-morita-equivalence/05-mrt-invariants.md` 首句改为「若对任意满足 $R \sim S$ 的环，只要 $R$ 具有某一性质就能推出 $S$ 也具有该性质，则称该性质是森田不变的。」；统一修正「对中心的 $a$ -> 对中心元素 $a$」「在映射上单 -> 在态射集上是单射」「另一个复合由同样的论证是恒等 -> 同理可证另一方向的复合也是恒等映射」「两条通道 -> 两种对应」「自然于 $N$ -> 关于 $N$ 是自然的」「本节中 $k$ 里 $1 + 1 \neq 0$ -> 本节假设域 $k$ 中 $1 + 1 \neq 0$」等；保留 `$R\text{-Mod}$` 标准数学记号与全部受保护术语。
  - **第 1-12 章误译与术语修正**：`01-modules-over-rings/03-lmod-right.md`「中心化子环 -> 交换子环」；`02-exact-sequences/01-exsq-diagrams.md`「短正合列 -> 正合列」并统一「正合列」「追图法」；`03-projective-modules/04-proj-ideal.md` 与 `07-proj-resolutions.md`「定义域 $R$ -> 整环 $R$」；`04-pid-modules-at-work/04-pidm-critical.md` 清除「这是 达尔」多余空格；`05-tensor-modules/06-tnsm-algebras.md` 消除「环 $R$ 上的一个环上的代数」重复；`06-hom-adjunction/06-hadj-commuting.md` 修正重复字与两处过度翻译的「当且仅当」；`07-injective-flat` / `08-tensor-algebras` 补译残留英文 `principal ideal domain`、`blade` 与人名，统一「延拓」「分式环」「零化」「表示矩阵」；`09-length-krull-schmidt` / `10-semisimple-modules` 纠正「使两个不可约表示交换 -> 交织两个不可约表示」，统一「稳定」「两条链」；`11-artin-wedderburn` / `12-jacobson-radical` 补全缺失谓语并纠正「对换位 -> 对于对换」「角元素 -> 左上角/右上角元素」。
  - **图标签与参考文献**：更新 3 个中文图标签 sidecar（`a6-artw-dimensions.yaml`、`a6-hadj-left-exact.yaml`、`a6-lmod-rows-columns.yaml`）并重画全部中文图；补译第 3 章 `chapter.yaml` 所引但此前缺失中文评语的 `suslin1976`，并润色 6 条 A6 评语（`baer1934`、`baer1940`、`eckmannschopf1953`、`hermite1851`、`mathlib2026`、`smith1861`）。
- **上游同步核对**：对照上游 `tamnd/math3-handbook` 最新 Release `v0.1.98` 及 `main` HEAD `90b7cc16e83ab235427cecaffdc5b5403c21131d`（`2027-01-01`），本地 A6 正文（189 文件）、图源程序、`lean/book.json` 与 74 条参考文献均为 0 差异（上游最后修改 A6 为 `566b1844ca`），无需重译。
- **版本与版权页**：A6 升版至 `0.1.98`（与上游最新 Release 对齐），版权页审校优化名单更新为 `Qwen 4 Max、Gemini 4 Neon (High)`。
- **校验与发布**：`style_check` 0、`refs_check` 72/72、`m3_finalize` 174 文件 0 错、`mhb figs --force` 129+23 图 0 失败、`mhb check` ×2 0/0、PDF 447 页（0 NUL / Missing character 0）、PreTeXt ALL CHECKS PASSED（931 编号）、知识库 ID 57 构建通过、`m3_webcheck` 932 查 931 一致（1 处前置图已知）、Release `v0.1.98` 已上线 A6 PDF/EPUB、官方规范网页版已推送（commit `4de1e388559f`，全站 2,154 页 0 faults / CSP 0 faults）。
- **上游英文原书勘误追评（A6，已提交 GitHub Issue #4105）**：反馈 6 处轻微表述/排版瑕疵（`05-tensor-modules/solutions.md:24` 未定义 $J$、`05-tensor-modules/07-tnsm-fields.md:85` 第 8 步缺循环缩进符 `|`、`09-length-krull-schmidt/02-flen-rings.md:33` 漏写 right、`03-projective-modules/exercises.md:73` 与 `07-proj-resolutions.md:91` 方向词 after、`12-jacobson-radical/notes.md:15` 应为不可分解投射模、`02-exact-sequences/06-exsq-index.md:41,57` 乘序前后不一致）。追评链接：https://github.com/tamnd/math3-handbook/issues/4105#issuecomment-8311132111 。

## 2027-01-03 F3《集合论》新卷翻译发布（v0.1.98，Gemini 4 Neon (High)）

- **上游同步**：对齐 `tamnd/math3-handbook` 最新 Release `v0.1.98` 及 `main` HEAD `90b7cc16e83ab235427cecaffdc5b5403c21131d`（同步 6 个更新正文文件与 17 个更新图文件，同步后 0 差异）。
- **翻译内容**：全部 141 个 md（11 章 + 前言 + 附录）、1 卷 + 11 章 yaml、79 个注册表概念术语、34 个图标签 sidecar（97 个唯一标签，重画 90+34 张中文图）、37 条新增参考文献中文评语（`refs.yaml` 增至 1,470 条，57/57 全覆盖）；`credits.yaml` 记 `model: Gemini 4 Neon (High)`。
- **校验与发布**：`m3_finalize` 141/141 0 错、`style_check` 0、`refs_check` 57/57、`mhb check` ×2 0/0（F1 回归 0/0）、PDF 358 页（0 NUL / Missing character 0）、PreTeXt ALL CHECKS PASSED（659 编号，34 张中文图）、知识库教材 ID 61（F 系列 folder_id=3）构建通过、`m3_webcheck` 660 查 659 一致（1 处前置图已知）、Release `v0.1.98` 已上线 PDF/EPUB、官方网页上线（commit `76e464601d4d`，全站 2,198 页 0 faults / CSP 0 faults）。
