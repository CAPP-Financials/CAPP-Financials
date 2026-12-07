### Purushottam Kumar

Strategy and analytics consultant with over 3 years of experience (7-market loyalty transformation, fraud detection, lead-propensity modelling) and an MBA. I build AI systems alongside the consulting work: diagnostics, evaluation harnesses, data-quality agents and retrieval pipelines. Open to full-time strategy and GenAI consulting roles, and to global opportunities.

Everything below is built on synthetic or public data and is labelled as such in each repo. Where tests mock the model, the repo says so.

---

**What I have built**

- [**Retention Diagnostic**](https://github.com/CAPP-Financials/retention-diagnostic): answers one question for a D2C founder, which first purchase leads to a second order and where repeat buying drops off. Numbers are computed by code, words by an LLM, and a deterministic checker rejects any answer that states a number it cannot trace to a source. Fictional brand, synthetic data with planted patterns; 11 tests pass.
- [**AI Production Readiness Evaluation**](https://github.com/CAPP-Financials/ai-production-readiness-eval): playbooks and a deterministic scorer that decide whether an AI system, RAG pipeline or agent is ready for production. 61 metrics across 7 modules, rates pass on their 95% confidence bound rather than their average, and evaluators never set the verdict. CI passing.
- [**Signal Integrity Diagnostic**](https://github.com/CAPP-Financials/sid-diagnostic): the engine behind [a free diagnostic](https://sid-site-phi.vercel.app) that estimates reconciliation leakage in banking fraud operations, enterprise AI spend and loyalty programmes, using fixed, disclosed arithmetic. Every build stage has a done condition checked by a script, including exact-equality parity testing and held-out golden cases. Runs client-side; nothing typed leaves the browser.
- [**10xConsulting**](https://10xconsulting-dusky.vercel.app): a live, hypothesis-first AI diagnostic (Next.js, Supabase, Trigger.dev) with quality gates, where a reviewer agent checks two AI analysts' work. 1,115 tests pass. The source repo is private; the live site is the demo.
- [**VeriGreen**](https://github.com/CAPP-Financials/verigreen): ESG claim substantiation. A Python service extracts claims from sustainability reports in three independent Claude passes, escalates disagreement, maps claims to GRI and SASB, and routes doubtful ones to a human review queue in a multi-tenant app. 140 ML-service tests with a mocked model; not validated on real reports.
- [**LangGraph Data Quality System**](https://github.com/CAPP-Financials/langgraph-dq-system): a five-agent state machine for profiling, validating and remediating data. 42 deterministic rules, no model in the validation path, two-key routing so only high-confidence fixes are applied automatically. 187 tests pass.
- [**Enterprise RAG Pipeline**](https://github.com/CAPP-Financials/enterprise-rag-pipeline): semantic chunking, BM25 plus dense hybrid retrieval, query expansion and RAGAS evaluation on LangGraph. 123 tests with a mocked LLM; relevance gains are a design target and have not been measured.
- [**HackerRank Orchestrate (September 2026)**](https://github.com/CAPP-Financials/hackerrank-orchestrate-september26): a 24-hour hackathon build, "Buy or Wait?", an agent that decides whether a user can safely afford a purchase. A deterministic forecasting and planning core, with Claude used only to extract facts from receipts and messages. 250 of 250 rows generated with no invariant violations; 17 of 25 sample requests matched exactly on the public samples.

Forked repositories on this profile are other people's projects kept for reference.

---

**Currently:** open to full-time Strategy and GenAI consulting roles, alongside independent AI consulting work.

[LinkedIn](https://www.linkedin.com/in/purushottamkumar-strategy/) · [Portfolio](https://portfolio-seven-dusky-78.vercel.app) · 193purushottam@gmail.com · Based in India (IST)
