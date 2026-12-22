# topjournal-fig-workflow

欢迎来到 **topjournal-fig-workflow** 的 Wiki。本项目是一套面向顶刊投稿的科学作图工作流：以 **8000 张 CC-BY/CC0 顶刊图语料**为参照，提供 **50 个纯 Python 模板**、**多面板组合器**，以及一个仅 **118KB 的本地 critic 审图器**。critic 在本地自动验收成图，检查版式与可读性问题，拉高做图下限，让每一张图在提交前先过一遍自动质检。

项目经历了 **battle 测试**的迭代优化，得分从 **54.2 提升到 100**；并完成了 **600 轮审计**，逐轮排查并修复根源问题。

## 核心组成

- **语料**：8000 张 CC-BY/CC0 顶刊图语料，作为版式、配色与图型参照。
- **模板**：50 个纯 Python 模板，开箱即用，输出出版级图形。
- **多面板组合器**：将多个子图组合为 (a)–(f) 多面板整图，统一标注与排版。
- **critic 审图器**：118KB 本地审图器，自动验收、快速反馈，拉高做图下限。
- **质量记录**：battle 测试 54.2 → 100；600 轮审计。

## 快速开始

```bash
git clone https://github.com/cjnlyr/topjournal-fig-workflow.git
cd topjournal-fig-workflow
pip install -r requirements.txt
```

用内置模板作图（示例：Kaplan–Meier 生存曲线）：

```python
from templates.extended_templates import plot_kaplan_meier_survival
```

用 critic 在本地检查成图：

```bash
python -m critic.score_figure my_survival.png --pdf my_survival.pdf
```

组合多面板整图：

```python
from workflow.panel_composer import compose_multipanel
```

## 模板列表概览

50 个纯 Python 模板分布在四个模块中：

| 模块 | 编号 | 概览 |
| --- | --- | --- |
| `templates/topjournal_styles.py` | #1–#6 | Raincloud+Delta、Pareto、Polar DNA Ring、Split-Triangle Matrix、1:1 Architecture、Forest+Waterfall |
| `templates/extended_templates.py` | #7–#18 | Kaplan–Meier、Clustered Heatmap、Volcano、UMAP、DID Event Study、ROC/PR/Calibration、Sankey、Ternary 等 |
| `templates/extended_templates_v4b.py` | #19–#30 | Confusion Matrix、Radar、Stacked Area、Ashby Quadrant、UpSet、Bland–Altman、SHAP Waterfall、ECDF 等 |
| `templates/extended_templates_v5.py` | #31–#50 | GO DotPlot、Manhattan、4PL IC50、Cumulative Incidence、scRNA DotPlot、Spec Curve、RDD、Lorenz/Gini 等 |

模板为纯 Python 实现，无需付费软件或特定操作系统；配合多面板组合器，可把单个子图拼成论文整图。

## critic 说明

critic 是本项目的本地审图器，权重仅 118KB，可在本地快速运行，对导出的 PNG/PDF 自动验收，目标是拉高做图下限——在投稿前拦截常见的版式问题，例如：

- 文字碰撞、重叠与溢出；
- 缺字 / 豆腐块与字体回退；
- 背景非纯白、对比过强、边缘裁切、字号过小；
- 色盲不友好配色与可访问性问题。

critic 给出自动验收结果与修改线索，形成「作图 → 审图 → 修改 → 复检」的闭环。battle 测试中，得分由 54.2 提升到 100；项目还完成了 600 轮审计，持续收紧验收标准。

> 注意：critic 只检查视觉与版式层面，不替代科学统计审查；投稿前仍请人工打开最终 PNG/PDF 复核。

## 语料说明

参照语料由 8000 张 CC-BY/CC0 顶刊图组成，仅收录开放许可（CC-BY / CC0）来源的图形，用于学习顶刊的图型、版式与配色规律，并支撑 critic 的训练与校准。使用语料中的图形时，请遵循其原始 CC-BY/CC0 许可并保留署名；语料的构成与合规说明见仓库中的 `DATA_CARD.md` 与 `NOTICE.md`。

## 许可证

本项目代码采用 **MIT** 许可证。语料图形遵循各自的 CC-BY/CC0 许可，详见仓库 `LICENSE` 与 `NOTICE.md`。
