# Animal Science AI Skills

用于动物与食品科学实验数据处理、多元统计与出版级绘图的 AI Agent 技能库。

## 包含技能

- `animal-trial-stats`：常规实验数据清洗、正态/方差齐性检验、ANOVA/非参数多重比较、三线表输出及绘图。
- `multivariate-omics-stats`：PLS-DA 建模与 200 次置换检验、VIP 值筛选及 Pearson/Spearman 相关性热图。

## 一键安装

```bash
# 安装全部技能（将 YOUR_USERNAME 替换为你的 GitHub 用户名）
npx skills add YOUR_USERNAME/animal-science-skills

# 仅安装单个技能
npx skills add YOUR_USERNAME/animal-science-skills --skill multivariate-omics-stats
```

## 目录结构

```text
animal-science-skills/
├── README.md
├── docs/
│   └── plot-style.md
└── skills/
    ├── animal-trial-stats/
    │   ├── SKILL.md
    │   └── references/
    │       └── plot-style.md
    └── multivariate-omics-stats/
        ├── SKILL.md
        └── references/
            └── plot-style.md
```
