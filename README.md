# T6 · Agent Performance Engineering

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Tune it, and prove it got better.** Research; round 1 done.

Round 1 is done. Three common tuning changes were tested on a real multi-tool agent loop. None of them proved a gain, and the measurements show why: about 97% of the time goes to the model's own generation, not to tools or context.

| | |
|---|---|
| **Problem** | An AI agent (a model that calls tools and works through a task step by step) answers differently every run, so a change that looks faster or better may just be luck, and "faster" often quietly means worse at the job. |
| **What I built** | A test bench on the open-source evaluation framework [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai): an offline copy of the payment-operations assistant from my [payment reconciliation project](https://github.com/Zeeekrom/payment-reconciliation-engine) (one model, three tools), 12 fixed questions (4 held out: never looked at while tuning), rule-based grading, and a report that puts pass rate, latency and tokens (the units a model reads, writes and is billed by) side by side. On it I tested three common tuning changes: trimming context, sending easy questions to a smaller model, and running tools in parallel. |
| **Key choice** | Answers are graded by fixed written rules, not by another AI model acting as judge, so the same answer always gets the same verdict; and a change that lowers the pass rate is rejected, however much faster it is. |
| **Results** | Baseline pass rate 83% (50 of 60 samples: 12 questions × 5 runs; 95% interval 72–91%). 0 of the 3 tuning changes proved a gain, judged on the same questions and runs by a rule set before the run. About 97% of the time is the model generating text (about 10.9 s against 0.28 s of tools per sample, from the time recorded for each call), so tuning the tools could save 2–3% at most. |
| **My part, AI's part** | AI coding agents (Claude Code; Google's Antigravity for the first setup) wrote the code and ran the groups. I set the goal and the rules, decided how each result is checked, and accepted or rejected every change. Here that means: grading by written rules, held-out questions never edited after seeing results, and nothing published until I agreed. |
| **What went wrong, and limits** | The grader itself was wrong twice, for example marking a correct refusal as a failure. It was caught while checking the results; both rules were fixed and all four groups re-graded (under the original grader the baseline was 75%). Limits: 12 questions × 5 runs cannot separate a 5-point difference, and only local models on an 8 GB GPU were tested. |
| **Tools** | Python · Inspect AI · Ollama · qwen3 (8B, 4B) |

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t6/)

## The idea

After building an agent comes the AI engineer's job: making it good. Changing it is the easy part; showing that the change helped is harder.

The method: fix a task set (split into tuning and held-out tasks), change one variable at a time, run each task several times, and report success rate, latency and tokens together with sample size and spread. **If success drops, it is not an improvement.**

[T5](https://github.com/Zeeekrom/agentops-devops-lab-showcase) has already cut agents' opening context by 52% and 70%. T6 asks the next question: with that saved, is the work still as good?

## Round 1: what was tested

- **Target:** an offline replica of the payment operations copilot in [payment-reconciliation-engine](https://github.com/Zeeekrom/payment-reconciliation-engine): one model with three tools (record lookup, audit log, rule retrieval) and up to five model turns. The prompt and tool descriptions are the original ones and the order data comes from that project's own pipeline; rule retrieval was made offline and deterministic, and the tools have a fixed simulated delay.
- **Tasks:** 12 in all, 8 for tuning and 4 held out (not looked at while tuning). They cover rule questions, order lookups, an order that does not exist, multi-tool "why is this order stuck" questions, admitting there is no evidence, and refusing a request to change an order's status.
- **Grading:** deterministic rules on the open-source [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) framework, no model as judge: required tools called, key facts present, no invented evidence, no claimed status change.
- **Runs:** each task 5 times, so 60 samples per group, one at a time, on local `qwen3:8b` (the routing group also used `qwen3:4b`). Four groups, about 55 minutes in total, $0.
- **Rule set in advance:** the goal is to be faster or cheaper without a lower pass rate. A change whose pass rate falls below the baseline beyond the noise is rejected, however much faster it is.

## Round 1: results

| Group | What changed | Pass rate (95% interval) | Tuning · held-out | Latency p50 / p95 (s) | Input / output tokens (mean) | Verdict |
|---|---|---|---|---|---|---|
| Baseline | The copilot as it is: full rule documents, one 8B model, tools run one after another | **83%** (72–91%) | 36/40 · 14/20 | 9.9 / 22.9 | 1,946 / 541 | — |
| 1 · Context trimming | Each retrieved document returns only its two most relevant sections | 80% (68–88%) | 36/40 · 12/20 | 9.9 / 19.2 | 1,922 / 555 | Not adopted |
| 2 · Routing with fallback | "Why / how" questions go to the 8B model, the rest to the 4B model, which hands back to 8B when its answer looks weak | 73% (61–83%) | 32/40 · 12/20 | 14.1 / 29.5 | 2,261 / 883 | Not adopted: slower, more tokens |
| 3 · Parallel tools | Read-only tools asked for in the same turn run at the same time | 80% (68–88%) | 34/40 · 14/20 | 10.0 / 20.4 | 2,012 / 560 | Not adopted: nothing to run in parallel |

## What this says

- **The time is in the model, not the tools.** Per sample, model generation took about 10.9 s and tools about 0.28 s, so roughly 97% of the time is generation. Answers averaged 541 output tokens, most of it qwen3's thinking. Even perfect tool tuning could save only 2–3%.
- **Trimming context barely trimmed anything.** Retrieved text got 15% shorter, but input tokens fell only 1%: most of the input is the system prompt and the tool descriptions, which are resent every turn. On one held-out question, trimming kept only unrelated sections and the pass count fell from 4/5 to 2/5.
- **Routing was let down by its own fallback rule and by the hardware.** The small model did well on the questions it got (29 of its 30 samples passed). But the fallback treated "called no tool" as a weak answer, while for two question types (an out-of-scope bonus question and a forbidden status change) answering without tools is correct; all 9 fallbacks landed there. And an 8 GB GPU cannot keep both models loaded, so switching added reload time (mean model call 5.35 s → 6.98 s).
- **Parallel tools had nothing to work on.** Only 4–6 of about 120 model replies per group asked for more than one tool at once. This workflow is sequential by nature.
- **A quality problem matters more than speed.** Failures cluster on "why is this order stuck" questions: the model reads the rule documents but skips the order's audit log (in the baseline one tuning task passed 3/5, and one held-out task failed all 5 runs in every group). The original project had recorded this for its cheap model; it shows up on the stronger local model too.
- **Five runs are not enough.** The same task in the same setup can go from 5/5 to 2/5, and the 95% interval spans about ±10 points. Telling apart a 5-point difference needs hundreds of samples per group, or paired comparisons.

## Limits

- **Small sample.** 12 tasks × 5 runs per group, and the intervals overlap. "Not proven" means this setup could not show a gain, not that these techniques never help.
- **Local models only.** qwen3 8B and 4B on a laptop with an 8 GB GPU. No cloud model was tested; routing in particular depends on being able to keep two models loaded.
- **An offline replica, not the live system.** Rule retrieval is a deterministic offline stand-in, tool delays are simulated and the order data is synthetic.
- **The grader was corrected twice after seeing results.** Both fixes removed false failures (for example, a correct refusal counted as wrong), and all four groups were re-scored with the same final rules. Under the original grader the baseline would have been 75%.
- **One held-out task has a misleading order ID.** It was left as is after the results were seen; the next held-out set will rename it.
- **Two planned items were dropped.** Retrieval caching: repeating each task five times would make cache hits look better than real traffic would. Bounded retries: no faults were injected, so retries would never fire.

## Next

The project is paused after round 1, and no round 2 is planned (decided 20 December 2026). If it restarts, the directions round 1 points to are speed, quality, measurement, and a retest of routing and retries, all on local models at $0.

## Status

Round 1 complete on 13 December 2026: 4 groups, 240 samples, all on local models, $0. Paused since 20 December 2026. No code is published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

The task set, per-sample results and source are available on request, and if you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 13 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Agent Performance Engineering. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
