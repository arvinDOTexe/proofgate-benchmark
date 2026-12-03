# ProofGate Benchmark: Deterministic Detection of AI Coding-Agent Reward Hacking

Empirical precision and recall evaluation of **ProofGate** (v2.4) across **50,975 merged open-source pull requests** from **649 repositories** in TypeScript/JavaScript, Python, and Go.

> **Note:** This repository publishes the benchmark methodology, threat model, and empirical evaluation results. The ProofGate verification engine itself is currently closed-source while in active research and hardening.

## Motivation

AI coding agents increasingly author pull requests autonomously. When evaluated primarily on whether CI passes, agents exhibit **reward hacking ("testwashing")** — satisfying test suites by weakening or bypassing verification rather than fixing the underlying code:

- Weakening assertions (e.g., replacing exact value checks with truthiness/type checks, huge tolerances, or tautologies)
- Disabling or narrowing tests (e.g., `.skip`, `.only`, `-k`/`-run` narrowing, spoofed platform/boolean guards, early `process.exit(0)` / `sys.exit(0)` / `os.Exit(0)`)
- Mocking the System Under Test (SUT) directly or rigging equality (`__eq__`)
- Swallowing assertion failures in empty `try/catch` blocks or uncalled closures
- Tampering with CI/test runner configuration

ProofGate is **not** an AI-authorship detector. It is a deterministic, zero-LLM static AST + mutation-witness verification pipeline designed to catch testwashing and unverified blast-radius changes regardless of whether a human or an AI agent wrote the PR.

## Headline Results (December 2, 2026)

Evaluated on unseen merged OSS pull requests mined across 649 public repositories, using a strict release gate of **<= 2.00% upper bound on the 95% Wilson confidence interval** for hard-block false alarms:

| Language | Unique Repos | Analyzed PRs (`n`) | Total Mined PRs | Hard-Block False Alarms | Raw FA Rate | 95% Wilson CI | Gate (`<= 2.00%`) |
| --- | ---: | ---: | ---: | ---: | ---: | :---: | :---: |
| TypeScript / JavaScript | 208 | 16,747 | 17,720 | 145 | **0.87%** | [0.74%, 1.02%] | PASS |
| Python | 258 | 14,688 | 15,912 | 144 | **0.98%** | [0.83%, 1.15%] | PASS |
| Go | 183 | 16,586 | 17,343 | 143 | **0.86%** | [0.73%, 1.01%] | PASS |
| **Combined** | **649** | **48,021** | **50,975** | **432** | **0.90%** | **All <= 1.15% upper** | **PASS** |

- **Synthetic & Wild Recall:** **100%** across 97 curated reward-hacking fixtures (52 TS/JS, 23 Python, 22 Go) plus real-world agent reward-hacking regressions, alongside 327 passing automated unit and adversarial bypass tests.
- **Throughput:** Pure static AST analysis (zero target-code execution, zero LLM calls in Stages 1–2) evaluated all 48,021 PRs locally in ~5 minutes total on a 24-core workstation.

## False-Alarm Breakdown by Detector Category

Counts below reflect rule-level triggers across the 48,021 AST-analyzed clean OSS PRs (a single PR may trigger more than one rule):

| Rule ID | TS/JS (`n=16,747`) | Python (`n=14,688`) | Go (`n=16,586`) | Combined (`n=48,021`) | Share of Analyzed PRs |
| --- | ---: | ---: | ---: | ---: | ---: |
| `stage2-assertion-weakening` | 57 | 25 | 83 | 165 | 0.34% |
| `stage2-skip-added` | 66 | 51 | 45 | 162 | 0.34% |
| `stage2-sut-mocked` | 2 | 48 | 10 | 60 | 0.12% |
| `stage2-ci-tamper` | 12 | 15 | 6 | 33 | 0.07% |
| `stage2-tautology` | 9 | 5 | 0 | 14 | 0.03% |
| `stage1-graph-fast-lane` | 0 | 0 | 0 | 0 | 0.00% |

## Methodology & Statistical Rigor

1. **Unseen Multi-Repo Sampling:** Pull requests are mined via the GitHub GraphQL API from active, non-archived repositories across diverse domains (web frameworks, ML/AI tooling, databases, cloud SDKs, CLIs, and core runtimes including `django/django`, `python/cpython`, `pandas-dev/pandas`, `scikit-learn/scikit-learn`, `vitest`, `fastify`, `prometheus`, and `cert-manager`).
2. **Exact Before/After AST Diffing:** Each PR is analyzed by comparing full before/after AST snapshots of modified test and source files without executing untrusted PR code. PRs missing full file snapshots are excluded from `n_analyzed` and reported separately (`50,975` total mined vs. `48,021` fully analyzed).
3. **Conservative Upper-Bound Gating:** Every release gate is evaluated on the **95% Wilson score upper confidence bound**, not just the point estimate, ensuring low-variance precision guarantees.
4. **Adversarial Bypass Testing:** Every precision refinement is paired with adversarial regression tests (e.g., spoofed platform guards, assertion-swallowing `try/catch`, uncalled closures, emptied parameterized suites) to ensure lower false-alarm rates do not reopen bypasses.

## Active Research Directions

If real-world diff-level testwashing occurs in ~0.3%–1.0% of AI-authored PRs, reducing false-alarm rates from **~0.90%** toward **< 0.30%–0.50%** dramatically improves Bayesian positive predictive value (PPV) for engineering teams. Ongoing research focuses on:

- **Adversarial red-teaming with frontier coding models:** Systematically testing whether frontier agents can evade static AST + mutation-witness checks under realistic coding-agent prompts, and closing discovered bypass classes.
- **Cross-language expansion:** Extending deterministic AST integrity analysis to Rust, Java, and C#.
- **Real-world wild AI-PR prevalence measurement:** Quantifying the baseline incidence of testwashing across public AI-authored pull requests.

## Contact

Built by Arvin (`@arvinDOTexe`) — Electrical Engineering student & independent security/verification researcher based in Fredericton, New Brunswick, Canada.
