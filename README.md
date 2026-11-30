# T6 · Agent Performance Engineering

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Tune it, and prove it got better**

## The idea

After building an agent comes the AI engineer's job: making it good. Changing it is the easy part; showing that the change helped is harder.

- **What to tune:** prompts, context, retrieval, tools, caching, model routing and fallback. Whether to fine-tune is decided last.
- **How to prove it:** fix the tasks, tune on some and keep the rest for the final test; change one thing at a time, run before and after several times and compare on the same task; look at success rate, latency and cost. If success drops, it is not an improvement. Sample size and spread are always reported.

[T5](https://github.com/Zeeekrom/agentops-devops-lab-showcase) has already cut agents' opening context by 52% and 70%. T6 asks the next question: with that saved, is the work still as good?

## Status

Planned. Nothing has been built yet, and no code is published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 30 November 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Agent Performance Engineering. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
