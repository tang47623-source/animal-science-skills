---
name: animal-trial-stats
description: 动物与食品科学常规实验数据清洗、正态/方差齐性检验、ANOVA/非参数多重比较、学术三线表输出及 SCI 出版级绘图。
---

# Animal Trial Stats（常规动物实验统计与绘图）

在处理动物饲养试验、食品理化指标、肉质/蛋品质、血清生化及表观消化率等常规分组实验数据时，严格按以下流程执行。

## 1. 执行前必读

- 任何绘图输出前，必须先读取并严格遵守 [plot-style.md](references/plot-style.md) 中的画布尺寸、字体字号、色盲友好配色与导出规范。
- 严禁跳过正态性与方差齐性检验直接套用单因素 ANOVA。

## 2. 标准分析流程

### Step 1：数据清洗与校验
1. 检查分组列（如 `Group` / `Treatment`）及重复样本编号，统一去除首尾空格与异常大小写。
2. 识别缺失值（`NaN` / 空白 / 非数值字符）并明确报告处理方式（剔除或按试验设计保留）；禁止静默填补 0。
3. 使用 `IQR`（1.5×IQR）或组内 `3σ` 原则标记潜在离群值，向用户列出离群样本后再决定是否剔除。

### Step 2：正态性与方差齐性检验
1. **正态性检验**：各组样本量 `n < 50` 时使用 Shapiro-Wilk 检验；`n >= 50` 时使用 Kolmogorov-Smirnov 检验。
2. **方差齐性检验**：使用 Levene 检验（`center='median'` 更稳健）。
3. **方法路由**：
   - 两组比较：满足正态+齐性用 Student's *t*-test；正态不齐性用 Welch's *t*-test；非正态用 Mann-Whitney *U* 检验。
   - 多组比较（>=3 组）：
     - 满足正态性且方差齐性：单因素 ANOVA（或含区组/时间因子的双因素/混合效应模型）+ Tukey HSD / Duncan / LSD 多重比较。
     - 正态但方差不齐：Welch's ANOVA + Games-Howell 事后检验。
     - 非正态分布：Kruskal-Wallis *H* 检验 + Dunn's 事后多重比较（采用 Benjamini-Hochberg FDR 或 Bonferroni 校正）。

### Step 3：三线表（Three-line Table）输出
- 输出格式同时提供 **Markdown 表格** 与 **CSV/Excel 文件**：
  - 数值表示为 `Mean ± SEM`（动物试验首选）或 `Mean ± SD`，保留一致的有效小数位数（通常 2 位）。
  - 同行/同列不同肩标小写字母（`a, b, c`）表示差异显著（`P < 0.05`）；相同字母或无字母表示差异不显著。
  - 列出精确 `P-value`（如 `0.023`，小于 `0.001` 时记为 `< 0.001`）。

### Step 4：出版级统计绘图
1. **图表类型选择**：
   - 常规组间比较（`n >= 5`）：推荐使用 **柱状图 + 散点叠加 + 误差棒（SEM/SD）** 或 **箱线图/小提琴图 + 散点**。
2. **样式强制要求**（详见 `references/plot-style.md`）：
   - 栏宽：`85 mm`（单栏）、`120-140 mm`（1.5 栏）或 `175 mm`（双栏组合图）。
   - 字体：`Arial`，子图标签 `10-12 pt` 加粗大写，轴标题 `8-9 pt`，刻度与图例 `7-8 pt`，`frameon=False`。
   - 配色：Control `#3C5488`（或 `#4D4D4D`），T1 `#E64B35`，T2 `#00A087`，T3 `#E69F00`，T4 `#8491B4`，T5 `#91D1C2`。
   - 显著性标注：使用字母标注法或星号括号（`* P < 0.05`, `** P < 0.01`, `*** P < 0.001`），字号 `7-8 pt`。
   - 导出：`pdf.fonttype = 42`、`svg.fonttype = 'none'`，同时保存 `.pdf`/`.svg` 与 600 DPI `.png`，参数 `bbox_inches='tight', pad_inches=0.05`。
