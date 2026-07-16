---
name: 3coding-visual
description: "数学建模编程实现与数据图表生成阶段。根据 ANALYSIS_MODELING_REPORT.md 编写可复现代码、运行求解、验证约束、输出 RESULTS_REPORT.md 并生成论文可用的数据驱动图表 PDF。"
allowed-tools: Bash(*), Read, Write, Edit, Grep, Glob, Agent, WebSearch, WebFetch
---

# 编程实现与数据图表生成

本 skill 承接 `2analysis-modeling`。目标是把 `reports/ANALYSIS_MODELING_REPORT.md` 里的模型和算法落实为可复现程序，跑出可信结果，并生成论文中需要的数据型图表。

## 数学建模规范参考

如需领域判断，读取 `../_references/math_modeling_norms.md` 中的“题型防错速查”“代码实现与结果”“编码阶段常见错误”和“图表与可视化”小节。该文件只作为规范知识库，不新增本阶段的固定产物。

## 阶段边界

- 本阶段负责：代码、实验运行、结果、结果表、数据驱动图表。
- 本阶段不负责：技术路线图、算法流程图、系统架构图、概念示意图。这些交给 `4drawio`。
- 本阶段不写论文正文，只为 `5writing` 提供可信数值和图表资产。

## 编码规范

### 两阶段执行（强制：先算后画）

每个求解脚本必须按此顺序执行，严禁边算边画：

```
第一阶段：纯计算
  数据加载 → 预处理 → 建模 → 求解 → 得到所有数值结果

第二阶段：检查 + 绘图
  → 打印每组数据的 min/max/mean/std/CV/amplitude（供论文引用）
  → 每种分析结果都画图
```

只有第一阶段全部完成并确认数据正确后，才能进入第二阶段画图。

### 公共头部模板

每个求解脚本开头必须包含以下骨架：

```python
import pandas as pd
import numpy as np
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import os, warnings
warnings.filterwarnings('ignore')

# ==== 跨平台中文字体 ====
plt.rcParams['font.sans-serif'] = ['STHeiti', 'SimHei', 'Heiti TC',
    'Arial Unicode MS', 'Hiragino Sans GB', 'PingFang SC',
    'Microsoft YaHei', 'Songti SC', 'DejaVu Sans']
plt.rcParams['axes.unicode_minus'] = False
plt.rcParams['figure.dpi'] = 150
plt.rcParams['savefig.dpi'] = 150
plt.rcParams['savefig.bbox'] = 'tight'

# ==== 工具函数 ====
def despine(ax):
    """去掉顶部和右侧边框"""
    ax.spines['top'].set_visible(False)
    ax.spines['right'].set_visible(False)

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
FIG_DIR = os.path.join(BASE_DIR, '..', '..', 'figures')
OUT_DIR = os.path.join(BASE_DIR, '..', '..', 'results')
os.makedirs(FIG_DIR, exist_ok=True)
os.makedirs(OUT_DIR, exist_ok=True)

def save_fig(fig, name_cn):
    fig.savefig(os.path.join(FIG_DIR, name_cn))
    plt.close(fig)

def save_csv(df, name_cn):
    df.to_csv(os.path.join(OUT_DIR, name_cn), index=False, encoding='utf-8-sig')
```

### 绘图库约束

**仅允许使用 matplotlib**，严禁 seaborn、plotly、plotnine、altair、bokeh、holoviews 及任何其他可视化库。

| 禁止 | 替代方案 |
|------|----------|
| `sns.set_style()` | `plt.rcParams` + `ax.grid(alpha=0.3, linestyle='--')` |
| `sns.color_palette()` | `plt.cm.viridis(np.linspace(0.1, 0.9, n))` |
| `sns.heatmap()` | `ax.imshow()` + `plt.colorbar()` |
| `sns.despine()` | `ax.spines['top'].set_visible(False)` 等 |

按需可引入：`xgboost`, `tensorflow`, `PyPDF2`, `python-docx`。

### 图表美观规范

- **配色**：优先使用内置 colormap（viridis、RdBu_r、tab10、Set3）
- **折线图**：线宽 ≥ 1.5pt，带标记点
- **柱状图**：柔和色 + 白边 `edgecolor='white', linewidth=0.5`
- **散点图**：`alpha=0.7`, `edgecolors='black', linewidth=0.5`
- **网格**：`ax.grid(alpha=0.3, linestyle='--')`
- **去边框**：`ax.spines['top'].set_visible(False)` + `ax.spines['right'].set_visible(False)`
- **禁止图上画 `set_title()`**：标题由论文 `\caption{}`（LaTeX）或 `caption:`（Typst）承担
- **图内仅允许**：数据、坐标轴标签和刻度、图例（三者均与论文语言一致）

### 中间数据保存

AI 在实现、求解和作图过程中，必须把关键中间过程保存成数据并做好记录：

- 清洗后的数据摘要
- 模型参数、迭代历史、约束检查
- 灵敏度分析过程数据
- 图表所用的数据源
- 运行日志

中间数据保存到 `results/` 目录，并在 `reports/RESULTS_REPORT.md` 中说明文件用途。

### 必要依赖

```
pandas, numpy, matplotlib, scipy, scikit-learn, chardet
```

### Step 1: 代码结构

按 `plan.md` 中"项目目录结构"创建 `code/` 和 `figures/` 骨架，再开始写代码。子问题数不一定是 3，按赛题实际数量调整。


### Step 2: 逐子问题实现

按子问题顺序实现，不要一次性写完不跑。

每个子问题必须完成：

1. 读取所需数据。
2. 实现模型或算法。
3. 验证约束。
4. 输出核心结果。
5. 绘制丰富的图表。
6. 在 `reports/RESULTS_REPORT.md` 中写清楚方法、关键数值和校验结果。

优化类问题必须先保证可行解，再优化目标值。预测类问题必须做训练/验证划分或合理误差评估。评价类问题必须说明指标方向、归一化方法和权重来源。机理/动力学类问题（A 题）必须验证守恒量、量纲一致性和数值收敛性。

### Step 3: 结果文件格式


AI 在实现、求解和作图过程中，必须把关键中间过程保存成数据并做好记录，例如清洗后的数据摘要、模型参数、迭代历史、约束检查、灵敏度分析过程、图表所用数据和运行日志。中间数据优先保存到 `figures/` 或 `code/outputs/`，并在 `reports/RESULTS_REPORT.md` 中说明文件用途。

`reports/RESULTS_REPORT.md` 推荐结构：

```markdown
# 计算结果

## 运行环境
## 数据读取与预处理
## 问题一结果
## 问题二结果
## 问题三结果
## 灵敏度分析
## 约束与一致性校验
## 与建模报告的一致性说明
## 可复现运行方式
```

所有数据和图表结果都必须出现在 `reports/RESULTS_REPORT.md` 中引用

### Step 4: 生成数据驱动图表

根据 `reports/ANALYSIS_MODELING_REPORT.md` 和 `reports/RESULTS_REPORT.md` 规划图表，生成 PDF 到 `figures/`。

典型图表（按题型选择，A 题禁用柱状图和饼状图）：

- **A 题 / 机理建模类（优先）**：
  - 物理结构示意图：坐标系、几何域、力学模型、传感器布局
  - 仿真结果曲线：时间序列、空间分布剖面、相图/相轨迹、参数扫描族曲线
  - 算法逻辑图：数值方法流程、求解器步骤、收敛判断逻辑
  - 对比分析图：数值解 vs 实验/解析解、不同参数/网格/模型的叠加对比、极限情形退化验证
- 优化类：收敛曲线、资源利用率、方案前后对比。
- 评价类：综合得分排序、雷达图、热力图、敏感性曲线。
- 数据理解（非 A 题）：分布图、趋势图、相关性图、箱线图。

**禁止使用：柱状图（Bar Chart）、饼状图（Pie Chart）**——A 题物理量对比改用多参数曲线叠加或散点对比图；占比信息改用表格。

图表要求：

- PDF 矢量输出，适合论文。
- 不在图内写大标题，标题交给论文 caption（Typst 的 `caption:` 或 LaTeX 的 `\caption{}`）。
- 中文论文图表使用中文坐标轴和图例；英文论文使用英文。
- 不生成流程图/架构图/路线图。

图表可以由主程序或独立脚本生成，不强制固定脚本名。无论采用哪种方式，都必须保存图表对应的数据来源和生成记录。
