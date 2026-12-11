<!-- Generated from main:wiki/ by tools/sync_github_wiki.py. -->
# 研究结论与证据

当前训练配方见[222/223 工程与算法基线](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/class-mean-baseline)，两档的训练与 TEST 证据分别见 [222](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-222-post-update-mean-hidden) 和 [223](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-223-post-update-mean-hidden)。历史两阶段方法及其证据见[算法公式](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/two-stage-business-credit)与[研究综述](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/research-synthesis)。下表按可复用的结论索引独立报告，具体实验的策略、执行提交和评分收据从[实验台账](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/experiment-ledger)定位。

[222 / 224：P90、P95 校准后的 Select 对照](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-224-select)区分了源域排序目标的合计贡献与迁移表现。

[227 对 222：逐轮建库与负例配比](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-227-epoch-bank-results)报告四轮 Choice Top-1，并区分源域和迁移面板。

| 研究结论 | 证据入口 |
| --- | --- |
| 同一模型在相同 SLURP 录音上的准确率受逐题候选影响，跨模型比较须固定菜单。 | [菜单回放、共同数据集与开源模型评测方案](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/external-jev-comparison) |
| 成员判据与邻类分界可以写成语义规约，在固定模型上改善新业务判决。 | [SLURP 68 类规约库](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/SLURP-68-source-cards) · [MINDS 留出验证](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-212-HOLDOUT) |
| 排序、成员概率、接收阈值作用不同。共享单调校准可以改变概率刻度，但不能纠正排错。 | [概率接口与训练机制](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/knowledge-cards-probability-and-rl) · [校准与目标的数学诊断](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-210-stage2-decision) |
| 同一两阶段端点从意图识别迁移到了话题分类和词义判决。 | [逐任务分母与结果](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-211#%E6%9C%AB%E7%82%B9%E8%AF%84%E6%B5%8B%E6%81%A2%E5%A4%8D%E4%B8%8E%E7%BB%93%E6%9E%9C) |
| 源域离线工作点上，强化学习提高接收覆盖率，正确 Top-1 被转交的比例下降。 | [Harness 路由结果](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-206) |
| 固定规约换录音能测到 Top-1 以外的误差。区分性、真卡绝对值和等价对尾部须一起验收。 | [端点概率诊断](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-213-select-postmortem) · [全量配对统计](https://github.com/chaosxingxc-orion/multimodal-jev/blob/main/wiki/reports/JEV-214-paired-comparison.json) · [同句异人：真规约与竞争规约分别复算](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-214-equivalent-pair-audit) |
| 样本标签冲突须在构造训练采样池前审计，难例资格和模型误收方向分别核对。 | [训练样本与标签冲突经验库](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/train-sample-label-conflicts) |
| 固定精度参照后，声学复用与形状组批能提高评分吞吐；适用范围依赖模型和评测面板。 | [已锁定的推理配置与验收](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/JEV-209-inference-latency) · [评测工程经验](https://github.com/chaosxingxc-orion/multimodal-jev/blob/main/docs/collaboration/evaluation-performance-review.md) |

完整实验包按[五步规约](https://github.com/chaosxingxc-orion/multimodal-jev/wiki/experiment-package)交付。端点报告保留分母、数据知识来源、策略身份和不确定性；启动收据或有限窗口只支持工程判断。

[主仓库中的源文档](https://github.com/chaosxingxc-orion/multimodal-jev/blob/main/wiki/reports/README.md)
