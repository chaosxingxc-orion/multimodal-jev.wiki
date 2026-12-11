<!-- Generated from main:wiki/ by tools/sync_github_wiki.py. -->
# Jev 研究 Wiki

Jev 直接听取录音，依据业务提供的[语义规约](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/semantic-specification)输出候选成员分数。当前工程与算法基线为 **222（0.6B / R128）和 223（1.7B / R384）**：用更新后的真配对类中心抽取负类，在同一阶段训练局部对比、成员概率、音文对应和组间偏序。每个锚点只训练 16 个业务配对，推理仍直接对规约与录音评分。

从[统一基线说明](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/class-mean-baseline)进入两档配置、公式、复现入口及同尺寸对照。以 223 为例，类中心采样相对全扫节省训练时间并改善 SIB 排序，但未在 MINDS 上保持同等概率间隔。后续按任务分别验收 Choice 和 0.1 概率间隔。

**最终选择依据。** 保留组间偏序、逐对概率间隔 0.1 和每步更新的类中心。源域校准 Select 支持保留排序项；[扩大间隔](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-226-margin03)和[逐轮建库](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-227-epoch-bank-results)都出现源域局部改善、迁移面板退化。后续改动以同尺寸基线的 E4 分库对照，分别检验排序、间隔及校准后的接收结果。

| 要回答的问题 | 阅读入口 |
| --- | --- |
| 两种 logit 怎样计算？怎样利用难例、语音对齐和偏序奖励？ | [222/223 类中心、配对与损失](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/class-mean-baseline) · [损失推导及历史参数](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/anchor-partial-order) |
| 历史两阶段方案验证了哪些能力？ | [研究目标、算法与结论](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/research-synthesis) |
| 改变候选的语义规约，能否改善判决？ | [SLURP 规约库](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/SLURP-68-source-cards) · [MINDS 固定权重换规约](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-212-HOLDOUT) |
| 在意图之外，语音判决还迁移到了哪些任务？ | [话题分类与多义词判决](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-211#%E6%9C%AB%E7%82%B9%E8%AF%84%E6%B5%8B%E6%81%A2%E5%A4%8D%E4%B8%8E%E7%BB%93%E6%9E%9C) |
| 偏序排序目标能否直接改善同任务 Select？ | [SLURP 上保留两项排序目标提高仅真规约通过率；MINDS 与 SIB 的迁移结果分列](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-224-select) |
| 强化学习能否帮助 Harness 少转交正确结果？ | [已测接收与转交收益](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-206) |
| 选对意图后，分数是否也稳定？ | [Choice 与 Select 的端点结论](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-214-results) |
| 如何复核一个数字，或用同一工程研究新任务？ | [复现与扩展指南](https://github.com/chaosxingxc-orion/multimodal-jev/blob/main/experiments/reproduce-and-extend.md) · [配置契约](https://github.com/chaosxingxc-orion/multimodal-jev/blob/main/experiments/pipelines/README.md) |

[实验台账](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/experiment-ledger)承担登记与派发；[报告索引](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/Reports)定位可引用证据。[五步实验包](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/experiment-package)和[报告模板](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/TEMPLATE)规定如何交付。历史口径见[早期实验总结](https://github.com/chaosxingxc-orion/multimodal-jev/blob/main/wiki/archive/2026-11-17-experiment-results.md)与[已退役研究线索引](https://github.com/chaosxingxc-orion/multimodal-jev/blob/main/wiki/archive/retired-worktrees-2026-12-01.md)。

[主仓库中的源文档](https://github.com/chaosxingxc-orion/multimodal-jev/blob/main/wiki/README.md)
