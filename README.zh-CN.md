# T6 · 智能体性能工程

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**调优，并证明真的变好了**

## 想法

会搭智能体之后，下一步是 AI Engineer 的活：把它调好。难的不是改，是说清楚改完真的更好。

- **调什么**：提示词、上下文、检索、工具、缓存、模型路由和失败回退；要不要微调，放到最后判断。
- **怎么证明**：任务固定，一部分用来调，一部分留着最后才测；一次只改一处，前后各跑几遍，同一道题对着比；看成功率、延迟和花费，成功率掉了就不算变好。样本多小、波动多大都写出来。

[T5](https://github.com/Zeeekrom/agentops-devops-lab-showcase/blob/main/README.zh-CN.md) 已经把智能体的开场上下文减了 52% 和 70%。T6 接着问：省下来以后，活做得一样好吗？

## 状态

已立项，还没做出来，这里没有代码。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

你要是碰到过同样的问题，我很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 11 月 30 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 Agent Performance Engineering，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
