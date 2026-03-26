# [项目名称]

## 项目概述
- **项目**: [一句话描述]
- **目标期刊/会议**: [如 IEEE TPEL]
- **当前阶段**: [实验/写作/审稿]

## ⚠️ 路径规范（必须严格遵守）

| 输出类型 | 保存路径 | 命名规范 |
|---------|---------|----------|
| 训练日志/loss 数据 | `results/training/` | `{实验名}_{日期}.csv` |
| 模型权重 | `results/checkpoints/` | `{模型名}_{epoch}.pt` |
| 生成图表 | `results/figures/` | 所有版本保留 |
| 分析结果 | `results/analysis/` | |
| 论文用图（精选） | `paper/figures/` | `fig_{章节}_{描述}.pdf` |
| 实验配置 | `configs/` | yaml/json 格式 |

**禁止**：不要将结果保存到项目根目录、src/、或任何其他位置。

## 工具与环境
- **Python**: 3.12, torch, torchdiffeq
- **MATLAB**: R2023b, SimplusGT. 命令前缀: `restoredefaultpath; matlabrc;`
- **LaTeX**: MiKTeX, 编译至少两遍以解析交叉引用

## Git 规范
- 提交后自动 push
- 大文件（数据、权重、.slxc）不进 git
