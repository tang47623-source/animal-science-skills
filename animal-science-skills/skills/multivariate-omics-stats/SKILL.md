---
name: multivariate-omics-stats
description: 组学与多维表型数据的 PLS-DA 建模、200 次置换检验、VIP 值筛选及 Pearson/Spearman 相关性热图绘制。
---

# Multivariate & Omics Stats（多元统计与组学分析）

适用于代谢组学（LC-MS/GC-MS）、脂肪酸/氨基酸谱、挥发性风味物质（GC-IMS/SPME-GC-MS）、16S rRNA 微生物组与表型关联分析。

## 1. 执行前必读

- 任何绘图输出前，必须先读取并严格遵守 [plot-style.md](references/plot-style.md) 中的画布尺寸、字体字号、热图色带与导出规范。

## 2. 标准分析流程

### Step 1：数据预处理与标准化
1. **缺失值过滤与填补**：剔除组内缺失率 > 50% 的特征；剩余缺失值使用最小值的一半（LOD/2）或 KNN 填补，并记录处理比例。
2. **变换与缩放**：
   - 组学峰面积/相对丰度数据通常先做 `log10` 或 `log2` 变换以缓解右偏分布。
   - 多元建模前按需采用 **Pareto 缩放**（代谢组学常用）或 **UV（Unit Variance / Z-score）缩放**。

### Step 2：无监督 PCA 与有监督 PLS-DA 建模
1. 先绘制 **PCA 得分图**（标注 PC1/PC2 解释率及 95% Hotelling's T2 置信椭圆），检查样本自然聚类与异常离群点。
2. 构建 **PLS-DA 模型**（多分类或两两比较），报告核心拟合与预测指标：`R2X`、`R2Y` 与交叉验证 `Q2`（通常采用 7-fold 或 LOO 交叉验证）。
3. **200 次置换检验（200-time Permutation Test）**：
   - 随机打乱分组标签 `n = 200` 次重新建模，绘制置换检验图（展示 `R2` 与 `Q2` 回归线）。
   - 判别标准：所有置换模型的 `R2`、`Q2` 均低于原始模型，且 `Q2` 回归线在 Y 轴截距 `< 0`（或 `< 0.05` 且呈明显正斜率），证明模型未过拟合。

### Step 3：VIP 值筛选与差异特征汇总
1. 计算各特征的 **VIP（Variable Importance in Projection）** 值。
2. 联合单变量检验（*t*-test / Mann-Whitney *U* / ANOVA + Benjamini-Hochberg FDR 校正）与倍数变化（Fold Change）：
   - 常用筛选阈值：`VIP > 1.0` 且 `P < 0.05`（或 `FDR < 0.05`），按需结合 `|log2FC| >= 1`。
3. 输出差异特征表（含 Feature、VIP、FC、log2FC、P-value、FDR 及上下调方向）及 **VIP 棒棒糖图 / 气泡图**。

### Step 4：Pearson / Spearman 相关性分析与热图
1. **相关性系数选择**：
   - 满足双变量正态分布且为线性关系：使用 **Pearson** 相关。
   - 非正态分布、含等级变量或微生物丰度/感官评分关联：使用 **Spearman** 秩相关。
2. **多重检验校正**：对相关矩阵的 P 值做 Benjamini-Hochberg（FDR）校正，并标注显著性星号（`* P < 0.05`, `** P < 0.01`, `*** P < 0.001`）。
3. **热图绘制强制规范**（详见 `references/plot-style.md`）：
   - **相关性热图**：必须使用对称发散色带 `RdBu_r`，色阶范围严格锁定 `vmin=-1, vmax=1`。
   - **单向数值热图**（如相对丰度/Z-score 展示）：使用 `viridis` 或 `YlOrRd`，严禁使用彩虹色（`jet` / `rainbow`）。
   - **字体与导出**：统一 `Arial`，图例无框，双格式保存 `.pdf`/`.svg`（`pdf.fonttype=42`, `svg.fonttype='none'`）与 600 DPI `.png`，`bbox_inches='tight', pad_inches=0.05`。
