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
6. **Audit the price group, not just the provider.** A relay's "0.1×" group and its "0.3×" group can be different backends with different token counting. The multiplier is marketing; the per-call token count is the price.

## Test set

Six synthetic tasks (no private data, safe for free tiers that train on inputs):

| # | Task | What it probes |
|---|------|----------------|
| 1 | Smoke test | Basic instruction following |
| 2 | Debugging | Finding two planted bugs (off-by-one, mutable default arg) and proposing minimal fixes |
| 3 | Long-document QA | Citing facts F01–F10 from a supplied document; must say "not mentioned" instead of fabricating |
| 4 | Structured output | Emitting valid, parseable JSON with no prose around it |
| 5–6 | A/B reasoning | Same logic problem at two thinking levels; checks answer correctness and whether higher effort actually helps |

## Results: nine-route matrix (Dec 2026)

Same six tasks, unchanged, across nine routes. Latency is wall-clock per task.

| Dimension | Gemini 4 Hydrogen (official, free) | Nemotron 3 Ultra (OpenRouter, free) | gpt-oss-120b (Groq, free) | DeepSeek V4.1 Flash (relay 0.38×) | DeepSeek V4.1 Flash (relay 0.05×) | GPT-6.2 Astra (relay "Plus" 0.1×) | GPT-6.2 Astra (relay "official" 0.3×) | Claude Sonnet 5.5 (relay 0.05×) | Command A (Cohere, trial) |
|---|---|---|---|---|---|---|---|---|---|
| Score | 6/6 | 6/6 | 5/6 | 6/6 | 6/6 | 6/6 | 6/6 | 6/6 | 4/6 |
| Debugging | ✓ 13.8s | ✓ 28.4s | ✓ 13.6s | ✓ 16.7s | ✓ 93.8s | ✓ 21.0s | ✓ 5.8s | ✓ 9.2s | ✓* 18.0s (both bugs found; also rewrote the test's assertion) |
| Long-document QA | ✓ 23.0s | ✓ 17.2s | ✗ degenerated; rerun fabricated a year, missed one fact | ✓ 15.1s | ✓ 26.7s | ✓ 48.0s | ✓ 6.9s | ✓ 12.3s | ✗ 12.6s (no fabrication; dropped 3 of 10 facts) |
| JSON output | ✓ 95.3s | ✓ 10.0s | ✓ 7.4s | ✓ 8.9s | ✓ 3.5s | ✓ 4.7s | ✓ 2.5s | ✓ 5.5s | ✓ 11.3s |
| A/B reasoning | ✓ 63.7/42.3s | ✓ 19.8/37.5s | ✓ 8.1/10.7s | ✓ 5.6/3.9s | ✓ 6.0/10.4s | ✓ 17.2/13.5s | ✓ 4.2/4.3s | ✓ 7.2s / 0.7s (relay cache replay) | medium ✓ 10.0s; high ✗ 9.8s (derived 560, concluded "500") |
| Failures | 3× 503, 2× timeout | none | 1× degeneration | 1× dropped conn. | 2× transient (retry OK) | 502s; 90.2s smoke | none | none | none |
| Tokens (in/out) | 4,210 / 5,984 | 6,303 / 4,046 | 4,902 / 8,355 | 4,099 / 5,581 | 3,936 / 10,025 | 30,127 / 3,008 | 4,512 / 880 | ~296,000 / 2,040 (incl. ~59K injected per fresh call) | 7,217 / 1,481 |
| Long-doc prompt tokens | 3,504 | 5,623 | 4,011 | 3,435 | 3,380 | 9,009 (3,940 + 5,069 injected) | 3,946 (= o200k 3,940 + 6) | 63,825 (~4,856 content + ~58,970 injected) | 4,188 (~500-token safety preamble on every call) |
| Cost of run | $0 (~$0.05 equiv.) | $0 | $0 | ¥0.0108 | ~¥0.0022 | ~¥0.04 | ~¥0.021 | ~¥0.04 (fresh calls; repeats ~¥0) | $0 trial (~$0.033 equiv.) |
| Verifiability | Official direct | Router, public pricing | Official hosting | Relay, verified genuine | Relay, verified genuine (2nd channel) | Relay: real GPT, web-reverse backend | Relay, verified official-API backend | Relay: genuine Claude backend, ~59K harness injection | Official direct |

### Findings

- **Capability is converging; reliability and cost are not.** Seven of nine routes scored 6/6. What separates them is failure rate, latency spread, and price — exactly the dimensions vendor benchmarks don't report.
- **Official-direct is not automatically the capability leader.** Cohere's Command A (official API, trial key) ran 6/6 requests with zero failures at 7.6–18.0s — more reliable than Hydrogen's free tier — but scored 4/6 on capability: it dropped 3 of 10 facts in the long-document task (without fabricating any), derived the correct 560 in the A/B task and then concluded "500", and "fixed" the debugging task partly by rewriting the test's assertion to match the buggy behavior. Near-miss errors, not hallucinations. Its ~500-token per-call input overhead is Cohere's documented safety-instruction insertion — disclosed and small, unlike the relays' 5K/59K undisclosed harnesses. Verdict: a trustworthy official lane, a notch below the 6/6 routes on this suite; verify its citations.
- **Free tiers differ wildly in practice.** Hydrogen's free tier returned three 503s and two timeouts in one run (13–95s per task); OpenRouter's free Nemotron route ran 6/6 with zero failures at 7–38s. "Free" is not one product.
- **The open-model speed king has a reliability hole.** gpt-oss-120b on Groq was fastest on structured output and A/B reasoning, but its long-document answer degenerated into repeated whitespace until the token cap; a rerun mostly worked but invented a year ("2023") and dropped a compliance fact. Fast is not the same as trustworthy for citation work.
- **A relay can be audited.** The DeepSeek relay reported `deepseek-flash` (the official API name for V4.1 Flash) with a constant system fingerprint across all calls, DeepSeek-style cache-token usage fields, and a long-document token fingerprint (3,435) in the DeepSeek tokenizer's range. Its billing log reconciled token-for-token with API-reported usage (the only delta was the one dropped request, billed for its partial generation). Effective price: 0.38× official off-peak. Verdict: genuine backend, honest counting, cheaper than direct — with the standing caveat that relay traffic is visible to the relay.
- **Tokenizer match ≠ official API.** The GPT relay's debugging prompt counted 260 input tokens — exactly the o200k content count (254) plus 6 tokens of chat overhead, strong evidence of a genuine GPT backend. But five of six calls carried ~5,069 extra input tokens (an injected system prompt), responses carried no system fingerprint, the model field echoed the alias instead of a dated snapshot, and sibling models returned 502s. Verdict: a real GPT-6.2 served through a ChatGPT Plus web-reverse backend, not the OpenAI API.
- **The multiplier is not the price.** The same relay sells GPT-6.2 Astra in a 0.1× "Plus" group and a 0.3× "official" group. The 0.1× group injects ~5,069 tokens into most calls, so a 15-character prompt bills 5,081 input tokens. The 0.3× group counts cleanly — all six prompts matched o200k content + 6 exactly (18/260/3,946/96/96/96) — returns `resp_`-style ids and OpenAI cache fields, ran 2.5–6.9s with zero failures, and cost *less* for the full run (~¥0.021 vs ~¥0.04). Short requests are ~100× cheaper on the "more expensive" group. Audit token counts per group; never trust the multiplier.
- **One relay, two DeepSeek channels — fingerprints tell them apart.** The 0.05× DeepSeek group also passed: constant fingerprint `fp_dsv41_prod1017` (official snapshot format, different from the 0.38× channel's), official cache-token fields, per-prompt counts slightly *below* the 0.38× channel, 6/6 with all citations correct. The price is time: smoke 82s, debugging 94s, and much longer reasoning output. Same model, same honesty, ~5× cheaper per task — for work that can wait.
- **Injection taxes come in sizes, and relays cache.** The Claude relay group (0.05×, AWS channel) is a genuine Anthropic backend — `msg_`-style ids, `ephemeral_5m` cache fields, 6/6 with the most careful long-document notes in the matrix (it flagged that two facts' dates couldn't be reconciled from the source). But every fresh call carries ~59,000 injected input tokens (a Claude Code-style harness: ~32K cache-read + ~26K cache-write), so a 15-character prompt bills 58,969 input tokens and the full run costs ~¥0.04 — the most expensive route measured, at the lowest multiplier. The relay also caches identical requests: a repeat returned in 0.7s billed as 1 input token. Two audit lessons: measure injected tokens per group (5K on GPT-Plus, 59K here), and never benchmark a relay with repeated prompts.
- **A/B thinking levels need harder questions.** Every route answered both levels correctly; level differences showed up in latency and reasoning tokens, not correctness. Recorded as a test-design lesson.
- **Writing splits three ways.** A five-task writing suite (polish, fact-constrained copy, tone-switching, continuation, plain-language rewrite) across the three candidate writing routes, with two tasks blind-picked by the author: GPT-6.2 Astra via the official relay group was the most balanced (45/50 — best fact-constrained copy, blind-picked continuation, clean constraint compliance, ~¥0.005 for five tasks). Claude Sonnet 5.5 won the polish blind pick and has the strongest tone control, but broke the word limit in three of five tasks — its ~59K-token injection buys prose quality, not obedience. DeepSeek V4.1 Flash was the fidelity leader (best plain-language rewrite, zero invented facts) with plainer style. Writing routing is now by sub-task, not by brand.

### Picks by use case

- **Daily dialogue, writing, long documents:** DeepSeek V4.1 Flash via the audited 0.38× relay group — fast, careful citations, cheap.
- **Batch and non-urgent work:** the same model via the 0.05× group — ~5× cheaper per task, budget for queueing latency.
- **GPT-specific work:** GPT-6.2 Astra via the relay's 0.3× official group — verified official-API backend, clean counting, fastest GPT route measured. The 0.1× Plus group only wins on very long outputs, and never for sensitive material.
- **Writing-first tasks:** GPT-6.2 Astra via the official relay group as the default writer (most balanced on the writing suite, blind-picked continuation, clean constraint compliance); Claude Sonnet 5.5 for polish and tone-sensitive drafts where its prose edge is perceptible — budget ~¥0.006 of injection overhead per fresh call and always re-check word limits, which it broke three times in five; DeepSeek for fidelity-critical rewrites. None of the relay routes for sensitive material (injected harnesses are opaque).
- **Zero-cost fallback:** Nemotron 3 Ultra free on OpenRouter — zero failures, 50 free requests/day.
- **Latency-sensitive structured tasks:** gpt-oss-120b on Groq — but never for citation-heavy long-document work without a verification pass.
- **Capability reference line:** Hydrogen — correct but flaky on the free tier; a baseline, not a daily driver.
- **Official-direct fallback:** Command A on Cohere — zero failures and no relay in the path, but capability a notch below the 6/6 routes on this suite; use where an official channel matters more than the last increment of accuracy, and verify citations.

## What I'm building

- **Evaluation harness** (Python, standard library only): runs the test set against any OpenAI-style or provider REST endpoint, logs latency, token usage, model id, system fingerprint, and failure modes per attempt
- **Relay auditor**: per-group authenticity checks — tokenizer-exact token accounting, fingerprint tracking, billing-log reconciliation
- **Agent workflows**: personal AI agents wired to real tools — email, calendar, GitHub, home devices — with approval gates on anything that sends, spends, or deletes
- **Provider scorecards**: verifiability (is the serving model disclosed?), pricing transparency (quote vs. actual charge), data policy (training opt-outs, zero-data-retention), and measured reliability

## Reproduce

Both harnesses are standard-library-only Python. Keys are read from the environment and never printed or logged. The OpenAI-compatible harness takes any chat-completions base URL via `--base`; run `--list-models` first to inspect the catalog and pricing flags before spending anything, and never benchmark a relay with repeated prompts (identical requests may be cache-replayed).

```bash
python3 gemini_free_test.py --dry-run            # prints the 6-task plan, no network
GEMINI_API_KEY=<your key> python3 gemini_free_test.py

python3 openai_compatible_eval.py --dry-run      # same 6 tasks, OpenAI-compatible endpoints
EVAL_API_KEY=<your key> python3 openai_compatible_eval.py --base <endpoint>/v1 --list-models
EVAL_API_KEY=<your key> python3 openai_compatible_eval.py --base <endpoint>/v1 --model <model-id> --label <short-name>
```

Per-attempt records include HTTP status, latency, token usage, the model ID the provider reports serving, and system fingerprint where returned. Per-route results for the nine-route matrix:

- [results/gemini-4-hydrogen-baseline-2026-12-05.md](results/gemini-4-hydrogen-baseline-2026-12-05.md)
- [results/openrouter-nemotron-2026-12-06.md](results/openrouter-nemotron-2026-12-06.md)
- [results/groq-gpt-oss-120b-2026-12-06.md](results/groq-gpt-oss-120b-2026-12-06.md)
- [results/deepseek-relay-2026-12-06.md](results/deepseek-relay-2026-12-06.md)
- [results/deepseek-relay-005x-2026-12-06.md](results/deepseek-relay-005x-2026-12-06.md)
- [results/gpt-6.2-astra-relay-plus-2026-12-06.md](results/gpt-6.2-astra-relay-plus-2026-12-06.md)
- [results/gpt-6.2-astra-relay-official-2026-12-06.md](results/gpt-6.2-astra-relay-official-2026-12-06.md)
- [results/claude-sonnet-5.5-relay-2026-12-06.md](results/claude-sonnet-5.5-relay-2026-12-06.md)
- [results/cohere-command-a-2026-12-06.md](results/cohere-command-a-2026-12-06.md)
- [results/writing-quality-2026-12-06.md](results/writing-quality-2026-12-06.md) — five-task writing suite across DeepSeek / GPT / Claude, with blind picks

## Roadmap

- **Grok evaluation**: add Grok to the matrix — reasoning quality, structured output, coding tasks, API reliability under repeated calls (connector scaffold ready; awaiting API access)
- GitHub Copilot (free tier) mini-test: three of the six tasks, filling the "free coding assistant" row
- Gemini 4 Neon paid comparison against the Hydrogen reference line
- Command A+ (Cohere's open-weight model, free within rate limits) same-suite run against Command A
- Audit the relay's remaining groups (Grok, GLM, Kimi) with the same fingerprint method
- ~~A writing-quality test set~~ — done 2026-12-06: GPT most balanced, Claude best polish/tone but weak on word limits, DeepSeek best fidelity (see Findings)
- Harder A/B questions that actually separate thinking levels
- Multi-day reliability sampling: failure rates are currently single-day observations

## Contact

- X: [@wueov8](https://x.com/wueov8)
- GitHub: [wujiangxiong33-cell](https://github.com/wujiangxiong33-cell)
