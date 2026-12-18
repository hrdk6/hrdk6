<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img src="assets/hero-light.svg" alt="Hardik Gaonkar — AI and ML systems that prove they work. CareFlow AI 0.955 Recall@1 and 0.995 Stay AUC, PillScope 100% Major DDI recall and 0% fake citations, FoodWise 0.984 backtest R squared, MachLume Studio 3.13 TOPS NPU and 2.4% prefill roofline error, 573 flagship automated tests." width="100%">
  </picture>

  <p>
    <a href="https://my-portfolio-hrdk2.vercel.app"><b>Portfolio</b></a> &nbsp;&middot;&nbsp;
    <a href="https://careflow-ai-theta.vercel.app"><b>CareFlow Live Demo</b></a> &nbsp;&middot;&nbsp;
    <a href="https://www.linkedin.com/in/hardik-gaonkar-b7706a376"><b>LinkedIn</b></a> &nbsp;&middot;&nbsp;
    <a href="mailto:hardikgaonkar2025@gmail.com"><b>Email</b></a> &nbsp;&middot;&nbsp;
    <a href="https://github.com/hrdk6/hrdk6/blob/main/assets/Hardik_Gaonkar_Resume.pdf"><b>Résumé</b></a>
  </p>
</div>

AI & ML undergraduate at **BMS Institute of Technology and Management, Bengaluru** (B.E., 2028). I own the full vertical slice — database access policies, ML and retrieval pipelines, edge vision, native Rust telemetry, and client interfaces — and don't call a system finished until held-out benchmarks, safety invariants, and CI gates prove it works.

## Flagship systems

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/hrdk6/CareFlow-AI">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/card-careflow-dark.svg">
          <source media="(prefers-color-scheme: light)" srcset="assets/card-careflow-light.svg">
          <img src="assets/card-careflow-light.svg" alt="CareFlow AI — Clinical AI platform with RBAC, hybrid RAG, calibrated XGBoost, and 3-pass PII gateway" width="100%">
        </picture>
      </a>
      <p>
        <b><a href="https://github.com/hrdk6/CareFlow-AI">CareFlow AI</a></b> &nbsp;&middot;&nbsp; <a href="https://careflow-ai-theta.vercel.app">Live Demo</a><br>
        Access-controlled hospital AI where PostgreSQL RBAC and row-level SQL run before retrieval, XGBoost scoring, or LLM calls — paired with a 3-pass PII privacy gateway, Discharge Co-Pilot, live SSE NEWS2 ward board, and HL7 FHIR R4 export.
      </p>
      <sub><code>Python 3.12</code> · <code>FastAPI</code> · <code>PostgreSQL 16 + pgvector</code> · <code>XGBoost + TreeSHAP</code> · <code>ONNX</code> · <code>Next.js 16</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/hrdk6/PillScope">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/card-pillscope-dark.svg">
          <source media="(prefers-color-scheme: light)" srcset="assets/card-pillscope-light.svg">
          <img src="assets/card-pillscope-light.svg" alt="PillScope — Safety-first Android medication copilot with LiteRT edge vision, 4-tier monotonic SSE safety pipeline, and RDKit molecular DDI ML" width="100%">
        </picture>
      </a>
      <p>
        <b><a href="https://github.com/hrdk6/PillScope">PillScope</a></b><br>
        Safety-first Android medication copilot. Filters blister strips on-device with a 44.3 KB LiteRT CNN + ML Kit OCR, locks duplicate salts and <code>MAJOR</code> DDIs in SSE frame 1 before ML or LLMs run, scores pairs with 2,098-d RDKit models, and verifies openFDA citations.
      </p>
      <sub><code>Kotlin 2.0</code> · <code>Jetpack Compose</code> · <code>LiteRT 2.0</code> · <code>FastAPI SSE</code> · <code>RDKit</code> · <code>LightGBM</code> · <code>PyTorch</code> · <code>pgvector</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/hrdk6/FoodWise_hrdk">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/card-foodwise-dark.svg">
          <source media="(prefers-color-scheme: light)" srcset="assets/card-foodwise-light.svg">
          <img src="assets/card-foodwise-light.svg" alt="FoodWise — Demand forecasting with 11-quantile conformal calibration, Newsvendor optimization, PostgreSQL 17 FORCE RLS, and surplus rescue" width="100%">
        </picture>
      </a>
      <p>
        <b><a href="https://github.com/hrdk6/FoodWise_hrdk">FoodWise</a></b><br>
        Multi-tenant demand forecasting, Hinglish feedback analytics, and FSSAI-gated surplus food rescue for college canteens. Runs a leakage-free 4-model zoo with Mondrian 11-quantile conformal calibration, Newsvendor prep optimization, PostgreSQL 17 <code>FORCE RLS</code>, and an offline React 19 PWA.
      </p>
      <sub><code>Python 3.12</code> · <code>FastAPI</code> · <code>PostgreSQL 17 (FORCE RLS)</code> · <code>LightGBM</code> · <code>scikit-learn</code> · <code>React 19</code> · <code>Docker</code></sub>
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/card-machlume-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="assets/card-machlume-light.svg">
        <img src="assets/card-machlume-light.svg" alt="MachLume Studio — Native Windows and Linux Rust and Tauri 2 AI hardware profiler with CPU, GPU, and NPU telemetry and roofline modeling" width="100%">
      </picture>
      <p>
        <b>MachLume Studio</b> &nbsp;&middot;&nbsp; <i>Private desktop app</i><br>
        Native Windows and Linux AI hardware profiler built in Rust and Tauri 2. Reads live CPU, RAPL power, Intel IGCL GPU, and DXCore NPU telemetry with zero drivers, benchmarks NPUs via OpenVINO, runs llama.cpp x86 kernels in Rust, and predicts LLM speeds on a calibrated roofline model.
      </p>
      <sub><code>Rust</code> · <code>Tauri 2</code> · <code>TypeScript</code> · <code>Preact</code> · <code>PDH / RAPL / IGCL / DXCore</code> · <code>OpenVINO</code> · <code>Ollama</code></sub>
    </td>
  </tr>
</table>

## Measured proof

| System | Primary benchmark | Safety & rigor gate | Tests |
| :-- | :-- | :-- | --: |
| **[CareFlow AI](https://github.com/hrdk6/CareFlow-AI)** | **0.955** Recall@1 · **0.977** MRR · **0.995** Stay AUC · **0.966** LOS R² | RBAC + row-level SQL before RAG/ML · leakage ablation rejected · **1.000** faithfulness | **247** |
| **[PillScope](https://github.com/hrdk6/PillScope)** | **100%** Major DDI recall (40 holdout pairs) · **44.3 KB** LiteRT CNN | Monotonic Tier-1 lock · 0 drug & 0 Murcko-scaffold overlap · **0%** fake citations | **42** |
| **[FoodWise](https://github.com/hrdk6/FoodWise_hrdk)** | **0.984 / 0.957** backtest R² (**0.986 / 0.974** live 28d) · **−21–25%** unserved food | `FORCE RLS` across 24 tables · as-of feature guard · 7-day shadow + Page-Hinkley drift | **144** |
| **MachLume Studio** *(private)* | **2.4%** prefill / **3.8%** decode LOO roofline error · **3.13 TOPS** Intel NPU | Scalar-checked Rust kernels · live hardware counter tests · allow-listed Tauri IPC | **140** |

## More projects & interactive labs

<details>
<summary><b>Browse 11 additional builds — applied AI systems, hackathon engines, and interactive study platforms</b></summary>
<br>

**Applied AI & systems builds**
- **[CatchUp](https://github.com/hrdk6/CatchUp)** — Native Android deadline listener, calendar sync, and multilingual (English / Hindi / Hinglish) voice reminder companion powered by `Gemini Decision 1`, `Gemini 4 Hydrogen`, and `Gemini 3.8 Live` behind a 6-gate guardrail pipeline and Quiet Hours engine (`Kotlin · Compose · Node/TS · React · WebSockets`).
- **[ClinicTune](https://github.com/hrdk6/Neural-Storm-Hackathon)** — Site-adaptive tuberculosis (chest X-ray) and diabetic retinopathy (fundus) screening aid using RAD-DINO & DINOv2 (ONNX) with local clinic conformal adaptation (TBX11K **0.82 → 0.97** ROC-AUC, Shenzhen **0.82 → 0.94**, 6/6 held-out hospitals calibrated ≥90%).
- **[NightTrace](https://github.com/hrdk6/Mitigata-Hackathon)** — Autonomous multi-agent PTES penetration-testing engine using a Blackboard architecture, default-deny Scope Guard, and proof-backed attack-path chaining (**38** tests).
- **[NETVISTA](https://github.com/hrdk6/NETVISTA)** — Visual network digital twin backed by real Mininet / Open vSwitch Linux routers, SimPy packet and fluid twins (within 0.5%, 1000× faster), adaptive routing (~15–55 ms reroute), intent assurance, and a grounded LLM copilot.
- **[GroundTruth](https://github.com/hrdk6/GroundTruth)** — Self-evaluating, version-aware RAG over Kubernetes docs with plain-SQL BM25 + pgvector, claim verification, and a self-audit that caught **13** measurement defects (**256** tests).
- **[FieldNote](https://github.com/hrdk6/FieldNote)** — Multi-agent market and competitor intelligence pipeline where four specialist agents research, critique, analyze, and write source-cited briefs.

**Interactive study platforms & portfolio**
- **[Manifold](https://github.com/hrdk6/Manifold)** — Visual ML study companion with 39 lessons, 58 interactive figures, 22 step-by-step solvers, Three.js loss landscape, and an in-browser WebGPU / BM25 RAG assistant.
- **[DSA Atlas](https://github.com/hrdk6/DSA-Atlas)** — Interactive Python DSA platform with 10 Three.js 3D scenes, in-browser Pyodide line-by-line visualizer, and 209 curated LeetCode problems verified by **560** test cases.
- **[Signal to Socket](https://github.com/hrdk6/Data-Communication-and-Networking)** — Offline-capable interactive Data Communication & Networking guide with 3D protocol scenes, network calculators, and a hybrid BM25F RAG study assistant.
- **[Computer Optimizations for ML](https://github.com/hrdk6/Computer-Optimizations-For-ML)** — Interactive web study guide covering systems-level machine learning optimizations.
- **[MyPortfolio](https://github.com/hrdk6/MyPortfolio)** — Zero-dependency sculptural claymorphism portfolio featuring interactive request-pipeline and 4-tier SSE simulators for CareFlow AI and PillScope.

</details>

## Engineering stack

| Area | Stack |
| :-- | :-- |
| **Languages** | Python · Rust · Kotlin · TypeScript · Go · SQL |
| **GenAI & safety** | Hybrid RAG (BM25 + pgvector) · cross-encoder reranking · citation & UUID verifiers · PII redaction (ONNX NER) · LLM agents · Gemini Live · Claude · OpenAI · Groq · Ollama |
| **ML, vision & hardware** | XGBoost · LightGBM · PyTorch · scikit-learn · RDKit · TreeSHAP · conformal prediction · ONNX Runtime · LiteRT 2.0 · OpenVINO · roofline modeling |
| **Backend, mobile & desktop** | FastAPI · PostgreSQL 16/17 (`pgvector`, `pg_trgm`, `FORCE RLS`) · Redis / ARQ · SSE · HL7 FHIR R4 · Jetpack Compose · Next.js 16 · React 19 · Tauri 2 |
| **Infra & verification** | Docker · Kubernetes · GitHub Actions CI gates · OpenTelemetry · Langfuse · MLflow · Prometheus · pytest · Vitest · JUnit · Cargo test |
