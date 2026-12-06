# T6 · Agent Performance Engineering

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Tune it, and prove it got better**

## The idea

After building an agent comes the AI engineer's job: making it good. Changing it is the easy part; showing that the change helped is harder.

- **Three bottlenecks targeted:**
  1. **Model routing:** route structured, low-complexity steps to smaller models with fallback on hard cases; measure pass rate, cost per solved task and routing error rate.
  2. **Context & caching:** trim and deduplicate long context, cache static prefixes, and compare cold vs warm runs against task quality.
  3. **Tool latency & retries:** separate model vs tool spans, parallelise independent read-only steps and enforce bounded retries; track p50/p95 latency and failure rates.
- **How improvement is proved:** fix a benchmark task set (split into tuning and held-out checks), change one variable at a time, run multiple trials before and after, and report success rate, latency and cost together with sample size and variance. If success drops, it is not an improvement.

[T5](https://github.com/Zeeekrom/agentops-devops-lab-showcase) has already cut agents' opening context by 52% and 70%. T6 asks the next question: with that saved, is the work still as good?

## Status

Planned. Design specification written; first baseline benchmark suite and controlled tuning trials have not started yet, and no code is published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 6 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Agent Performance Engineering. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
