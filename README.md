# Mahasree Divya

**Senior AI/ML & Distributed Systems Engineer · ML Platforms · Distributed Systems · LLM Applications**

Hyderabad, India (Remote) · [LinkedIn](https://www.linkedin.com/in/mahasree-divya-95074b236/) · [mahasreedivya1005@gmail.com](mailto:mahasreedivya1005@gmail.com)

Senior AI/ML and distributed systems engineer with more than a decade of experience building large-scale ML platforms, real-time prediction infrastructure, and production LLM applications.

Currently **Senior Software Engineer — AI/ML & Distributed Systems at Uber**, working on the Michelangelo ML platform, real-time feature pipelines, model serving, and an LLM-powered support-automation platform. Previously **Software Engineer II — Azure AI & Copilot Platforms at Microsoft**, building retrieval, orchestration, and telemetry services for enterprise knowledge products. Outside work I build reproducible systems for LLM caching, agent evaluation, and hybrid retrieval.

## Selected public projects

All repositories below are MIT-licensed, include a test suite and README, and publish reproducible evidence. Benchmarks run on CPU; synthetic or simulated inputs are labelled as such.

### Agent systems & evaluation

- **[rl-desktop-gym](https://github.com/mahasreedivya1005-create/rl-desktop-gym)** — Offline Gymnasium environments that simulate three desktop apps (files, settings, mail) and grade computer-use agents by final application state. Seven tasks, deterministic replay, action masks, JSONL trajectories, and a tabular REINFORCE baseline. **Evidence:** 76 tests, CI passing; scripted planner solved 100% of tasks; 2,100 seeded evaluation episodes in 4.7 s.
- **[agent-eval-suite](https://github.com/mahasreedivya1005-create/agent-eval-suite)** — Deterministic evaluation harness for tool-using agents: YAML task specs, typed assertion DSL, hard gates, weighted rubrics, isolated runners, and an 18-rule task linter. **Evidence:** 42 tests, CI passing; on 18 example tasks, the reference agent scored 18/18 and a deterministic defective agent scored 0/18 (mean 0.067).
- **[realtime-voice-agent](https://github.com/mahasreedivya1005-create/realtime-voice-agent)** — Streaming VAD → STT → LLM → TTS pipeline on `asyncio` with barge-in cancellation, bounded queues, Telugu-English code-mix handling, and an 800 ms latency-budget checker. **Evidence:** 48 tests passed, 1 skipped, CI passing; in a seeded **simulated** 50-turn benchmark, first-clause streaming cut voice-to-voice p50 from 930 to 716 ms and raised turns within budget from 24% to 74%.

### Retrieval & inference infrastructure

- **[semantic-cache-proxy](https://github.com/mahasreedivya1005-create/semantic-cache-proxy)** — OpenAI-compatible proxy with a SHA-256 exact fast path and tenant-isolated semantic cache using quantized MiniLM ONNX embeddings, TTL/LRU eviction, request-policy bypass, and Prometheus metrics. **Evidence:** 76 tests, CI passing; on a 500-entry CPU benchmark, semantic lookup p95 was 1.39 ms, semantic HTTP hit p50 was 1.61 ms vs a 359 ms simulated upstream, exact repeats hit 100%, and strict paraphrase recall was 37.5% at 4.2% negative FPR.
- **[hybrid-search-reranker](https://github.com/mahasreedivya1005-create/hybrid-search-reranker)** — BM25 + dense MiniLM retrieval fused with Reciprocal Rank Fusion and an optional ONNX cross-encoder reranker, with FastAPI service, index persistence, and graded ablations. **Evidence:** 84 tests, CI passing; on a bundled synthetic 128-passage / 38-query benchmark, RRF hybrid led NDCG@10 at **0.858** (BM25 0.794, dense 0.855) with 1.23 ms p95. Cross-encoder reranking did **not** improve NDCG here (0.848) and raised p50 to 89.5 ms, which the README reports as a negative result and latency trade-off.

### ML systems & applied evaluation

- **[checkpoint-surgeon](https://github.com/mahasreedivya1005-create/checkpoint-surgeon)** — Safety-first CLI to inspect, diff, health-check, and repair PyTorch checkpoints before training resumes incorrectly. Detects NaN/Inf weights, dead units, optimizer anomalies, missing scheduler/RNG/EMA state, and wrapper prefixes; repairs are reload-verified with JSON audit reports. **Evidence:** 44 tests, CI passing; the demo detects injected NaN weights, a negative optimizer moment, dead units, and missing resume state.
- **[ope-bench](https://github.com/mahasreedivya1005-create/ope-bench)** — Off-policy evaluation benchmark with exactly computable ground truth, IPS/SNIPS/clipped-IPS/DR estimators, paired bootstrap intervals, and a lower-confidence-bound deploy gate. **Evidence:** 24 tests, CI passing; over 200 replications where the new policy is truly worse, naive IPS deployed it 44% of the time vs 3.5% for gated IPS and 0.5% for gated clipped-DR.
- **[student-performance-ml](https://github.com/mahasreedivya1005-create/student-performance-ml)** — Leakage-safe early-warning pipeline over 52.7K synthetic assessment records from 2,500 students, with a hard day-60 feature cutoff, section-grouped CV, recall-targeted thresholds, Bayesian knowledge tracing, and balanced team formation. **Evidence:** 47 tests, CI passing; holdout PR-AUC 0.448 vs 0.132 base rate and 82.1% recall, while whole-term leakage inflated PR-AUC to 0.826.
- **[ipl-win-probability](https://github.com/mahasreedivya1005-create/ipl-win-probability)** — Ball-by-ball T20 win probability with chained XGBoost score and chase models, monotone constraints, match-level evaluation, and a replay dashboard. **Evidence:** 34 tests, CI passing; synthetic 1,200-match benchmark, with the ball-level leak shown numerically (log loss 0.357 vs 0.429 for match-level folds).

## How I work

- **Grade state, not transcripts.** An agent should get credit for the final application state, not for saying the right thing.
- **Measure the baseline and the ablation.** A result is only useful if the alternative and the cost are visible.
- **Disclose simulated and synthetic evidence.** It keeps a portfolio honest and makes the next experiment obvious.
- **Leave the next engineer a quickstart.** README, tests, CI, limitations, and one command to reproduce.

## Elsewhere

- [LinkedIn](https://www.linkedin.com/in/mahasree-divya-95074b236/) — full experience across Uber, Microsoft, and independent AI infrastructure work.
- [Email](mailto:mahasreedivya1005@gmail.com) — best for technical conversations and roles in agent evaluation, AI platform engineering, retrieval, or applied LLM systems.
