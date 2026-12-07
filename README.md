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

## Planned Round 1

The benchmark design and stack selection for Round 1 are now locked in (execution has not started yet):

- **Target workflow:** reuse a real multi-tool payment operations copilot loop from [payment-reconciliation-engine](https://github.com/Zeeekrom/payment-reconciliation-engine) (exact record lookup, audit log inspection and rule retrieval, which already has a documented cheap-vs-strong tool-use trade-off), expanded with a fixed synthetic tuning/held-out task set.
- **Evaluation harness:** built on the open-source [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) framework with deterministic pass/fail checks (tool usage, evidence grounding and ungrounded refusal).
- **Controlled variable plan:** measure a baseline first (unpruned opening context, single strong model, cold cache, sequential tools), then isolate one variable per trial: (1) context pruning + static-prefix/retrieval caching, (2) small-model routing with strong-model fallback, and (3) parallel read-only tool calls with bounded retries.
- **Model plan:** validate the full baseline and single-variable matrix on zero-cost local models first before any budgeted cloud API comparison.

## Status

Planned (0 benchmark runs executed yet). Design specification and Round 1 workflow/harness selection are complete; implementation and baseline measurements have not started, and no code is published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 7 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Agent Performance Engineering. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
