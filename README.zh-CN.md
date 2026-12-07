# T6 · 智能体性能工程

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**调优，并证明真的变好了**

## 想法

会搭智能体之后，下一步是 AI Engineer 的活：把它调好。难的不是改，是说清楚改完真的更好。

- **重点攻关三类瓶颈**：
  1. **模型路由**：结构化、低复杂度步骤先试小模型路由，遇难例回退大模型，盯住通过率、单任务成本与误判率。
  2. **上下文与缓存**：限制并去重长上下文、对固定前缀做缓存，对比冷暖运行与长任务质量是否退化。
  3. **工具耗时与重试**：拆分模型与工具耗时区间，对独立只读步骤做并行，加上有界重试，盯住 p50/p95 与工具错误率。
- **怎么证明变好了**：固定一组任务（划分调优集与保留测试集），每轮只改一个变量，前后各重复跑多次，同时公布样本量、波动范围、成功率、延迟和成本；**只要成功率掉了就不算优化**。

[T5](https://github.com/Zeeekrom/agentops-devops-lab-showcase/blob/main/README.zh-CN.md) 已经把智能体的开场上下文减了 52% 和 70%。T6 接着问：省下来以后，活做得一样好吗？

## 第一轮实测规划

第一轮的靶场工作流与评测选型已定稿（尚未开工，0 实测）：

- **复用工作流**：基于 [payment-reconciliation-engine](https://github.com/Zeeekrom/payment-reconciliation-engine) 的多工具支付运维 Copilot 循环（精确查单、审计日志查询、规则语义检索，已有小模型偷懒与串行耗时的实测痛点），扩展为固定合成调优集与保留验证集。
- **评测底座**：采用开源评测框架 [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) 挂载确定性检查（工具调用覆盖、证据依据与无依据拒答）。
- **单变量对照计划**：先测基线（未裁剪冗长开场上下文、单一强模型、冷缓存、工具串行），再逐一孤立验证三个变量：（1）上下文裁剪与静态前缀/检索缓存；（2）小模型路由与难例回退；（3）独立只读工具并行调度与有界重试。
- **模型策略**：优先在零花费的本地模型环境跑通基线与全部对照，再视需要按小额预算补充云端 API 对照。

## 状态

已立项并完成第一轮靶场与框架选型（0 实测，代码编写与基线运行尚未启动），这里没有代码。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

你要是碰到过同样的问题，我很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 7 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 Agent Performance Engineering，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
