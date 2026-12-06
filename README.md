# AI Model Evaluation Notes

Independent, reproducible evaluations of LLM APIs and AI developer tools — measured, not marketed.

I'm Jasen, an indie builder who evaluates AI models and API services with hands-on tests before committing money or production workflows to them. This repo collects my evaluation methodology, test harnesses, and results.

## Why this exists

AI services make a lot of claims: model names, benchmark scores, "Pro" tiers. Many of those claims can't be verified from the outside. My approach is simple:

1. **Verify before paying.** Check the official pricing page, free-tier terms, and data-usage policy first. If a provider won't say which model actually serves my requests, that's a finding in itself.
2. **Same questions, every provider.** A fixed synthetic test set run unchanged across models, so results are comparable.
3. **Track failures, not just answers.** 503s, timeouts, and latency spread are part of the product. A model that answers brilliantly 70% of the time is a different product from one that answers well 99% of the time.
4. **Count the real cost.** Token usage per test, converted to paid-equivalent cost, even on free tiers.
5. **Fingerprint routed providers.** For relays and routers, record the model id and system fingerprint each response reports, compare per-prompt token counts against the official tokenizer, and reconcile the backend billing log against API-reported usage. A relay that passes all four checks is probably honest; one that fails any is a finding.

## Test set

Six synthetic tasks (no private data, safe for free tiers that train on inputs):

| # | Task | What it probes |
|---|------|----------------|
| 1 | Smoke test | Basic instruction following |
| 2 | Debugging | Finding two planted bugs (off-by-one, mutable default arg) and proposing minimal fixes |
| 3 | Long-document QA | Citing facts F01–F10 from a supplied document; must say "not mentioned" instead of fabricating |
| 4 | Structured output | Emitting valid, parseable JSON with no prose around it |
| 5–6 | A/B reasoning | Same logic problem at two thinking levels; checks answer correctness and whether higher effort actually helps |

## Results: five-provider matrix (Dec 2026)

Same six tasks, unchanged, across five routes. Latency is wall-clock per task.

| Dimension | Gemini 4 Hydrogen (official, free tier) | Nemotron 3 Ultra 550B (OpenRouter, free) | gpt-oss-120b (Groq, free tier) | DeepSeek V4.1 Flash (relay) | GPT-6.2 Astra (relay, "Plus" group) |
|---|---|---|---|---|---|
| Score | 6/6 | 6/6 | 5/6 | 6/6 | 6/6 |
| Debugging | ✓ 13.8s | ✓ 28.4s | ✓ 13.6s | ✓ 16.7s | ✓ 21.0s |
| Long-document QA | ✓ 23.0s | ✓ 17.2s | ✗ degenerated into repeated spaces; rerun fabricated a year and missed one fact | ✓ 15.1s, most careful "not mentioned" handling | ✓ 48.0s, all citations correct |
| JSON output | ✓ 95.3s | ✓ 10.0s | ✓ 7.4s | ✓ 8.9s | ✓ 4.7s |
| A/B reasoning | ✓ 63.7s / 42.3s | ✓ 19.8s / 37.5s | ✓ 8.1s / 10.7s | ✓ 5.6s / 3.9s | ✓ 17.2s / 13.5s |
| Failures | 3× 503, 2× timeout | none | 1× generation degeneration | 1× dropped connection (retry OK) | 502s on sibling models; smoke took 90.2s |
| Tokens (in/out) | 4,210 / 5,984 | 6,303 / 4,046 | 4,902 / 8,355 | 4,099 / 5,581 | 30,127 / 3,008 (incl. ~5,069 injected prompt tokens on 5 of 6 calls) |
| Long-doc prompt fingerprint | 3,504 tok | 5,623 tok | 4,011 tok | 3,435 tok | 9,009 tok = 3,940 content + 5,069 injected |
| Cost of run | $0 (free tier; ~$0.05 paid-equivalent) | $0 | $0 (~$0.006 at list) | ¥0.0108 — 0.38× the official off-peak price | ~¥0.04 at 0.1× list (failures billed too) |
| Verifiability | Official direct | Router, but public pricing + per-call usage | Official hosting of an open model | Relay, verified (see below) | Relay, partially verified: real GPT tokenizer, web-reverse backend (see below) |

### Findings

- **Capability is converging; reliability and cost are not.** Three of four routes scored 6/6. What separates them is failure rate, latency spread, and price — exactly the dimensions vendor benchmarks don't report.
- **Free tiers differ wildly in practice.** Hydrogen's free tier returned three 503s and two timeouts in one run (13–95s per task); OpenRouter's free Nemotron route ran 6/6 with zero failures at 7–38s. "Free" is not one product.
- **The open-model speed king has a reliability hole.** gpt-oss-120b on Groq was fastest on structured output and A/B reasoning, but its long-document answer degenerated into repeated whitespace until the token cap; a rerun mostly worked but invented a year ("2023") and dropped a compliance fact. Fast is not the same as trustworthy for citation work.
- **A relay can be audited.** The DeepSeek relay reported `deepseek-flash` (the official API name for V4.1 Flash) with a constant system fingerprint across all calls, DeepSeek-style cache-token usage fields, and a long-document token fingerprint (3,435) in the DeepSeek tokenizer's range. Its billing log reconciled token-for-token with API-reported usage (the only delta was the one dropped request, billed for its partial generation). Effective price: 0.38× official off-peak. Verdict: genuine backend, honest counting, cheaper than direct — with the standing caveat that relay traffic is visible to the relay.
- **Tokenizer match ≠ official API.** The GPT relay's debugging prompt counted 260 input tokens — exactly the o200k content count (254) plus 6 tokens of chat overhead, strong evidence of a genuine GPT backend. But five of six calls carried ~5,069 extra input tokens (an injected system prompt), responses carried no system fingerprint, the model field echoed the alias instead of a dated snapshot, and sibling models returned 502s. Verdict: a real GPT-6.2 served through a ChatGPT Plus web-reverse backend, not the OpenAI API. Capability tied for first (6/6); latency spread (4.7–90.2s) and short-request cost (a 15-character prompt billed 5,081 input tokens) make it an occasional-use route, not a daily driver. Billing ratio checked out at exactly the advertised 0.1× of list.
- **A/B thinking levels need harder questions.** All four routes answered both levels correctly; level differences showed up in latency and reasoning tokens, not correctness. Recorded as a test-design lesson.

### Picks by use case

- **Daily dialogue, writing, long documents:** DeepSeek V4.1 Flash via the audited relay — fastest A/B, most careful citations, cheapest paid route.
- **Zero-cost fallback:** Nemotron 3 Ultra free on OpenRouter — zero failures, 50 free requests/day.
- **Latency-sensitive structured tasks:** gpt-oss-120b on Groq — but never for citation-heavy long-document work without a verification pass.
- **Capability reference line:** Hydrogen — correct but flaky on the free tier; a baseline, not a daily driver.
- **Occasional GPT-specific work:** GPT-6.2 Astra via the relay — 6/6 capability at 0.1× list price, but budget for injected-prompt overhead and 502 retries; never for sensitive material.

## What I'm building

- **Evaluation harness** (Python, standard library only): runs the test set against any OpenAI-style or provider REST endpoint, logs latency, token usage, model id, system fingerprint, and failure modes per attempt
- **Agent workflows**: personal AI agents wired to real tools — email, calendar, GitHub, home devices — with approval gates on anything that sends, spends, or deletes
- **Provider scorecards**: verifiability (is the serving model disclosed?), pricing transparency (quote vs. actual charge), data policy (training opt-outs, zero-data-retention), and measured reliability

## Roadmap

- **Grok evaluation**: add Grok to the matrix — reasoning quality, structured output, coding tasks, API reliability under repeated calls (connector scaffold ready; awaiting API access)
- GitHub Copilot (free tier) mini-test: three of the six tasks, filling the "free coding assistant" row
- Gemini 4 Neon paid comparison against the Hydrogen reference line
- Harder A/B questions that actually separate thinking levels
- Multi-day reliability sampling: failure rates are currently single-day observations

## Contact

- X: [@wueov8](https://x.com/wueov8)
- GitHub: [wujiangxiong33-cell](https://github.com/wujiangxiong33-cell)
