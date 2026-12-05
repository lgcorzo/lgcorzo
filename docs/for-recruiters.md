# For Recruiters & Technical Reviewers (`checked 2026-12-05`)

> **2-Minute Summary:** Independent systems & AI infrastructure engineering by Luis Galo Corzo (`@lgcorzo`). Full portal: [lgcorzo.github.io/for-recruiters.html](https://lgcorzo.github.io/for-recruiters.html).

## Role & Core Stack
- **Focus:** Rust systems programming, Kubernetes platform engineering, MLOps/LLMOps, and supply-chain security.
- **Stack:** Rust (Edition 2024/2021, Tokio, Axum, kube-rs), Python (MLflow, DVC, pytest), Kubernetes, gVisor (`runsc`), Hatchet, Kafka, OpenZiti mTLS, Prometheus/Grafana.

## Original vs. Derived vs. Forked Flagships
| Repository | Classification | License | Summary |
| :--- | :--- | :--- | :--- |
| [`rust_CACD_autonomous_factory`](https://github.com/lgcorzo/rust_CACD_autonomous_factory) | **ORIGINAL** | Apache-2.0 | 5-crate Rust CA/CD orchestrator: Kafka ingestion + 5 durable Hatchet steps (6 stages end to end) + gVisor sandboxes + HITL PR gate. |
| [`llmops-python-package`](https://github.com/lgcorzo/llmops-python-package) | **ORIGINAL** | MIT | LLMOps evaluation, prompt linting, and Hatchet workflow DSLs. |
| [`fastapi-autogen-team`](https://github.com/lgcorzo/fastapi-autogen-team) | **ORIGINAL** | MIT | Native Rust (`Axum` + `Rig`) OpenAI-compatible SSE multi-agent service. |
| [`lgcorzo.github.io`](https://github.com/lgcorzo/lgcorzo.github.io) | **ORIGINAL** | MIT | Public engineering portal, evidence manifest, and deterministic claim checks. |
| [`mlops-python-package`](https://github.com/lgcorzo/mlops-python-package) | **DERIVED** (`fmind/mlops-python-package`) | MIT | Deterministic MLOps reference package adapted as a live validation target. |
| [`speckit-superpowers-bridge`](https://github.com/lgcorzo/speckit-superpowers-bridge) | **FORK** (`lihan3238/speckit-superpowers-bridge`) | MIT | Spec-Kit to Superpowers workflow bridge. |

## Affiliation and IP
Dark Gravity Lab is an independent personal research and engineering project developed by Luis Galo Corzo on personal hardware and personal time, outside of any current or former employer. All original code is released under open-source licenses (Apache-2.0 / MIT per repository); forked and derived repositories retain their respective upstream licenses and authorship.
