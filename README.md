# AI Model Evaluation Notes

Independent, reproducible evaluations of LLM APIs and AI developer tools — measured, not marketed.

I'm Jasen, an indie builder who evaluates AI models and API services with hands-on tests before committing money or production workflows to them. This repo collects my evaluation methodology, test harnesses, and results.

## Why this exists

AI services make a lot of claims: model names, benchmark scores, "Pro" tiers. Many of those claims can't be verified from the outside. My approach is simple:

1. **Verify before paying.** Check the official pricing page, free-tier terms, and data-usage policy first. If a provider won't say which model actually serves my requests, that's a finding in itself.
2. **Same questions, every provider.** A fixed synthetic test set run unchanged across models, so results are comparable.
3. **Track failures, not just answers.** 503s, timeouts, and latency spread are part of the product. A model that answers brilliantly 70% of the time is a different product from one that answers well 99% of the time.
4. **Count the real cost.** Token usage per test, converted to paid-equivalent cost, even on free tiers.

## Test set

Six synthetic tasks (no private data, safe for free tiers that train on inputs):

| # | Task | What it probes |
|---|------|----------------|
| 1 | Smoke test | Basic instruction following |
| 2 | Debugging | Finding two planted bugs (off-by-one, mutable default arg) and proposing minimal fixes |
| 3 | Long-document QA | Citing facts F01–F10 from a supplied document; must say "not mentioned" instead of fabricating |
| 4 | Structured output | Emitting valid, parseable JSON with no prose around it |
| 5–6 | A/B reasoning | Same logic problem at two thinking levels; checks answer correctness and whether higher effort actually helps |

## Results so far

### Gemini 4 Hydrogen (official API, free tier) — baseline, Dec 2025

- **6/6 tasks correct**, including both planted bugs found and zero fabricated citations on the long-document task
- **Availability was the weak point:** three 503 "high demand" errors and two timeouts across the run; single-task latency ranged from 13s to 95s
- **Cost:** 4,210 input tokens, 5,984 output+thinking tokens for the successful run — about $0.05 at paid rates, $0 on the free tier
- **A/B note:** medium and high thinking levels both answered correctly; high was faster (42s vs 64s). The question was too easy to separate the tiers — recorded as a test-design lesson, not a model verdict

This baseline is the reference line for upcoming same-question comparisons against other providers.

## What I'm building

- **Evaluation harness** (Python, standard library only): runs the test set against any OpenAI-style or provider REST endpoint, logs latency, token usage, and failure modes per attempt
- **Agent workflows**: personal AI agents wired to real tools — email, calendar, GitHub, home devices — with approval gates on anything that sends, spends, or deletes
- **Provider scorecards**: verifiability (is the serving model disclosed?), pricing transparency (quote vs. actual charge), data policy (training opt-outs, zero-data-retention), and measured reliability

## Roadmap

- Same-question comparison: Gemini 4 Neon, GitHub Copilot (free tier), and routed API providers
- **Grok evaluation**: add Grok to the test matrix — reasoning quality, structured output, coding tasks, and API reliability under repeated calls
- Harder A/B questions that actually separate thinking levels

## Contact

- X: [@wueov8](https://x.com/wueov8)
- GitHub: [wujiangxiong33-cell](https://github.com/wujiangxiong33-cell)
