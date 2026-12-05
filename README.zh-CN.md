# 墨尔本封路与绕行方案分析

在墨尔本 CBD 的这组仿真中，封路使每次汽车出行平均多花 7.53 秒。在封路的路网上新增绕行道路后，平均耗时又增加了 0.098 秒。每轮 934 次汽车出行中，仅有 6 次被观测到完整通过新增路段。

[查看交互结果](https://matsim-melbourne-p2.blueheron8.chatgpt.site) · [阅读中文分析](docs/DETOUR_ANALYSIS_ZH.md) · [English](README.md)

## 如何比较三个方案

同一批 1,037 名模拟出行者使用相同的活动计划。原路网、封路和封路后增加绕行道路三个方案，各用三个随机种子运行，共产生 32,607 条模拟出行记录。一次出行可以经过多个路段，因此 SQL 分别统计使用新路的出行次数和路段通行次数。可查看[统计查询](sql/queries/07_detour_usage.sql)和[各随机种子的汇总数据](portfolio/evidence/sql/)。

## 在本地复核

按[安装步骤](README.md#query-the-published-results)配置 Python 环境后，下面的命令可以直接查询仓库附带的汇总数据。

```bash
python -m scripts.assistant '绕行比封路汽车平均耗时多多少秒' --engine deterministic
```

回答附有运行编号，便于核对数据来源。也可接入本地 Qwen3，让模型从预设的只读工具中选择查询，再由 SQL 或 Python 计算。公开展示页提供的是已保存的查询示例。[本地助手设置](docs/AI_ASSISTANT.md) · [十月评估记录](docs/AI_EVALUATION.md)

如需重新运行仿真，请先[准备外部数据](docs/DATA_PREPARATION.md)，再按[运行说明](docs/RUNNING.md)启动 Docker 环境。[项目分工与上游来源](docs/CONTRIBUTIONS.md) · [早期版本的中文技术说明](README.zh.md)
