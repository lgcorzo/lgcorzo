<!-- DARK-GRAVITY-CONTEXT:START -->
## Dark Gravity Autonomous Software Factory Context

**Dark Gravity** is a Kubernetes-native, **Continuous Agentic / Continuous Deployment (CA/CD)** autonomous software engineering factory — do **NOT** evaluate this profile repository (`lgcorzo`) in isolation without reading the ecosystem context below.

- **This Repository's Tier & Role**: `public_portal` — GitHub Profile entry point routing human reviewers and AI coding/auditing agents to the unified Dark Gravity portal, AI Auditor Pack, and multi-repository topology.
- **Mandatory Ecosystem Read Order (< 5 min)**:
  1. [./DARK_GRAVITY_MANIFEST.md](./DARK_GRAVITY_MANIFEST.md) — Concise machine- and human-readable ecosystem manifest
  2. [./ARCHITECTURE.md](./ARCHITECTURE.md) — Profile architecture & ecosystem entry routing
  3. [./REPOSITORIES.md](./REPOSITORIES.md) — Full multi-repository ecosystem topology
  4. Unified Entry Portal: <https://lgcorzo.github.io/start-here> (Agent Entry: <https://lgcorzo.github.io/ai-agents>)
  5. AI Auditor Pack: <https://lgcorzo.github.io/docs/auditor/>
- **Canonical Ecosystem Invariants**:
  - **Portfolio Reconciliation**: `63` public repositories (`61` active + `2` archived = `22` non-fork [`21` active + `1` archived] + `41` forks [`40` active + `1` archived `kes`] under `MAINTAINED_FORK_PROFILE`; `69` historical baseline; `71` Spec `004` inventory [`63` public + `8` private]). `lgcorzo/kes` is permanently `FROZEN_READONLY`.
  - **Mission Lifecycle**: Kafka event ingestion (`mission-ingestion`) followed by **5 Hatchet durable workflow steps** (`rustant-plan`, `zeroclaw-execute`, `zeroclaw-validate`, `rustant-review`, `factory-deliver`).
  - **Isolation & HITL Gate**: Untrusted execution routes through `gVisor` (`runsc`) (`FR-008`/`CTRL-02` kept `TESTED` until `AUD-010` closes) and **Vertex 4 HITL** strictly prohibits autonomous merges into `main`.
  - **Compliance Qualification**: Technical controls support traceability and audit readiness; **no third-party certification (EU AI Act, SOC 2 Type II, or ISO/IEC 25059) is claimed**.
<!-- DARK-GRAVITY-CONTEXT:END -->

# AGENTS.md — `lgcorzo` Profile Repository Rules

- Never push directly to `main`; use feature branches and manual PR merges (Vertex 4 HITL).
- Enforce `DOC-011`: keep private repository identifiers, internal cluster IPs, and workstation paths out of `README.md` and profile assets.
- Keep repository totals (`63` public = `61` active + `2` archived = `22` non-fork + `41` forks) and workflow phases (`5` Hatchet steps post-Kafka ingestion) synchronized with `lgcorzo.github.io/data/canonical-claims.json`.
