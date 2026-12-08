<div align="center">
  <h1>Hi, I'm Gedipudi Darshani 👋</h1>
  <p><b>AI & Data Science Engineer • Deep Learning Researcher • Distributed Systems Builder</b></p>

  <a href="https://gedipudidarshani.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-047857?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/>
  </a>
  <a href="https://www.linkedin.com/in/gedipudi-darshani-1024b9285/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:gedipudidarshani@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://leetcode.com/u/darshanigedipudi/" target="_blank">
    <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/>
  </a>
  <a href="https://www.kaggle.com/gedipudidarshani" target="_blank">
    <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle"/>
  </a>
</div>

---

### ⚡ At a Glance

> 🌐 **[Live Engineering Portfolio & Resume](https://gedipudidarshani.vercel.app/)** • 🏆 **IBM Z Datathon: 2nd (2025) · 3rd APAC (2026)** • 🎓 **9.17 CGPA (Dept. Rank 4)** • 🚗 **Incoming Intern @ Stellantis** • 🛰️ **Physics-Guided GenAI** • ⚡ **Kafka & Outbox Systems**

---

### 📖 The Story

I started with a simple question: *why do promising ML models break when moved from clean datasets to messy real-world environments?* That curiosity pulled me from foundational Python and Java problem-solving into **physics-guided generative models, clinical vision-language systems, and fault-tolerant data pipelines**.

With **Team BIG IRON**, I placed **2nd in the IBM Z Datathon 2025** (Chennai In-Person Track) for building an explainable cardiac MRI diagnostic platform—earning an invitation to present our architecture at the **IBM Systems Development Lab (ISDL)** in Bengaluru—and followed it up in **2026** by securing **3rd Place in the APAC Region ($500 prize)** with `VEXORA (FlowGuard)` as part of a team. Across research and team builds, I focus on three lanes: **remote sensing colorization (`GeoColor-AI` — IEEE-format conference paper, status: [FILL: submitted / accepted / published])**, **clinical multimodal models (`EndoScan-VLM` — research prototype)**, and **event-driven enterprise backends (team project `SyncKar`)**.

---

### 🧠 Engineering Philosophy

<table>
<tr>
<td width="33%">

```text
┌───────────────────────┐
│   PHYSICS & DATA      │
│───────────────────────│
│ Black-box models fail │
│ out of distribution.  │
│                       │
│ Anchor deep learning  │
│ in domain priors and  │
│ measurable telemetry. │
└───────────────────────┘
```
</td>
<td width="33%">

```text
┌───────────────────────┐
│   RESILIENT BY DESIGN │
│───────────────────────│
│ Distributed pipelines │
│ will drop packets and │
│ face retries.         │
│                       │
│ Build with outboxes,  │
│ idempotency & audits. │
└───────────────────────┘
```
</td>
<td width="33%">

```text
┌───────────────────────┐
│   PROOF > HYPE        │
│───────────────────────│
│ Benchmarks verified.  │
│ Architectures tested. │
│ Systems shipped.      │
│                       │
│ Every claim backed by │
│ reproducible metrics. │
└───────────────────────┘
```
</td>
</tr>
</table>

---

### ⚡ Core Domains

| 🛰️ Generative & Vision AI | 🏥 Clinical & Multimodal AI | ⚙️ Distributed & Cloud Systems | 📊 Agentic & Graph ML |
| :--- | :--- | :--- | :--- |
| Homomorphic Despeckling · ResNet-18 FiLM · Latent Diffusion · OpenCV · PyTorch | ResNet-34 · DistilBERT · cross-attention fusion · MobileNetV2 · Grad-CAM | Apache Kafka · PostgreSQL Outbox · Redis · FastAPI · IBM Db2 & Cloud | Multi-Agent Guardrails · XGBoost · TreeSHAP · IBM LinuxONE · AML Graph Tracing |
| *Translating noisy sensor signals into actionable imagery.* | *Explainable, patient-level-validated diagnostics where false negatives cost lives.* | *Outbox-pattern event streaming with tamper-evident audit logs.* | *Evidence-grounded reasoning and real-time anomaly detection at scale.* |

---

### 🚀 Featured Systems

> **How to read this section.** Projects are grouped by my involvement: **built by me** first, then **team projects**, then
> **open source**. Every number links to a file in the linked repo, and where a result is a limitation I say so.

#### Built by me

##### 1. [`GeoColor-AI-SAR-Colorization`](https://github.com/Gedipudidarshani/GeoColor-AI-SAR-Colorization) — IEEE-format conference paper (status: [FILL])
**Physics-Guided SAR-to-Optical Colorization with Radiometry-Preserving Despeckling** · *Team project, co-authors listed in the repo. My contribution: [FILL: exactly which parts I implemented]*
* Translates Sentinel-1 SAR into optical-like RGB using a multiplicative speckle prior (E[F] = 1) and terrain FiLM conditioning. On **600 tiles from 8 held-out scenes** the final model scores **14.33 dB PSNR, +1.75 dB over Pix2Pix** (wins on 8/8 scenes). The +0.18 dB gain over a plain U-Net (tile-level p = 0.013) is **not significant when scenes are the unit** (95% CI −0.56 to +0.79 dB); the repo says so and re-derives these numbers in tests ([results](https://github.com/Gedipudidarshani/GeoColor-AI-SAR-Colorization/blob/main/results/metrics.json)).
* `PyTorch` `Radar Physics` `ResNet-18 FiLM` `OpenCV` `Streamlit`

##### 2. [`EndoScan-VLM`](https://github.com/Gedipudidarshani/EndoScan-VLM) — research prototype
**Multimodal pelvic-MRI + symptom-text model (ResNet-34 patch tokens × DistilBERT tokens, cross-attention, Grad-CAM)**
* FastAPI service, Streamlit UI, DICOM pipeline and patient-level split code. **No diagnostic performance is claimed:** no labelled endometriosis data exists yet, so patient-level validation is pending and earlier accuracy figures (which came from synthetic/example data) have been withdrawn. See the [model card](https://github.com/Gedipudidarshani/EndoScan-VLM/blob/main/MODEL_CARD.md).
* Paper: [FILL: title, venue, status (published / accepted / under review), DOI or link]
* `PyTorch` `timm` `Transformers` `FastAPI` `Grad-CAM`

##### 3. [`RESQ-4.0`](https://github.com/Gedipudidarshani/RESQ-4.0) — Diwali Hacks (Voice: Listen & Act) · Top 10 Finalist [FILL: link to results page]
**Failure-aware 112 emergency call-taker co-pilot: incident continuity engine** · [FILL: live demo URL] · [FILL: video URL]
* Rule-based Tamil/English intent extraction (text, not audio), caller-vs-incident location separation, SQLite persistence with restart recovery, idempotent dispatch proposals and operator-authorised actions. **141 tests** (exhaustive state machine, safety invariants, 10 scripted scenarios). **No labelled call set exists, so accuracy and latency are not measured**; an earlier hard-coded benchmark was removed ([PR]()).
* `FastAPI` `SQLite` `SSE` `Pydantic`

##### 4. [`ring-trace`](https://github.com/Gedipudidarshani/ring-trace) — K! Hacks 4.0 (Team Twilight)
**Adversarial Prosecutor-vs-Defender AML investigation engine with deterministic evidence stress-tests**
* On a labelled **76-case synthetic suite** (including adversarial cases) it reaches **84% decision accuracy vs 58% for a detector-only baseline**, cutting false escalations from 68% to 16% and withholding corrupt-record cases (7/7), while **missing 2 of 4 hard archetypes** (documented). Its deterministic validator rejected 456/456 injected bad claims (a test of the validator, not of any LLM). Agents are deterministic and rule-based, not LLMs; all numbers come from `GET /api/benchmark/run`.
* `FastAPI` `Graph analysis` `Deterministic validation`

#### Team projects (my role stated per project)

##### 5. [`Explainable-Fund-Flow-Tracing-for-Fraud-Detection`](https://github.com/Gedipudidarshani/Explainable-Fund-Flow-Tracing-for-Fraud-Detection) — 🥉 3rd Place APAC, IBM Z Datathon 2026
**VEXORA (FlowGuard) — AML transaction-graph engine on IBM LinuxONE** · *Team project. My role: [FILL: what I actually did]*
* ML-led alert triage with Snap ML + XGBoost on LinuxONE. The team's own review is explicit that results must not be mixed: on **IBM's public benchmark PR-AUC is 0.0325** (recall@1% 36.2%), whereas **0.749 is on the team's synthetic bank data**, about 23× higher because of generator quirks ([claim register](https://github.com/Gedipudidarshani/Explainable-Fund-Flow-Tracing-for-Fraud-Detection/blob/main/docs/CLAIM_REGISTER.md)). [FILL or remove: "86 ms p50" and "200/200 decision parity", which I could not trace to a file in the repo.]
* `IBM LinuxONE` `Snap ML` `XGBoost` `TreeSHAP` `watsonx`

##### 6. [`SyncKar-AI4BHARAT`](https://github.com/Gedipudidarshani/SyncKar-AI4BHARAT) — AI for Bharat Hackathon
**Bidirectional event-driven interoperability layer for Karnataka's Single Window System** · *Team project. My role: [FILL]*
* Kafka, PostgreSQL transactional outbox, Redis idempotency keys and a hash-chained audit ledger.
* `Python` `Apache Kafka` `PostgreSQL` `Redis` `FastAPI`

##### 7. [`AI-Powered-Heart-MRI-Classification-for-Clinical-Decision-Support-1-`](https://github.com/Gedipudidarshani/AI-Powered-Heart-MRI-Classification-for-Clinical-Decision-Support-1-) — 🥈 2nd Place, IBM Z Datathon 2025
**Explainable cardiac MRI triage platform** · *Team project (Team BIG IRON). My role: [FILL]*
* MobileNetV2 with Grad-CAM and Integrated Gradients, Flask, IBM Db2 and IBM Cloud Object Storage; presented at IBM ISDL Bengaluru.
* `TensorFlow` `Keras` `Grad-CAM` `Flask` `IBM Db2` `IBM Cloud`

##### 8. [`KisanNetra`](https://github.com/Gedipudidarshani/KisanNetra) — SIH 2026
**Offline-first edge-AI paddy disease & pest sentinel** · *Team project. My role: [FILL]*
* 5.8 MB FP32 ONNX MobileNetV3 models and ESP32 soil telemetry; **pest accuracy 94.98% (95% CI 93.13–96.35, n = 717)**, disease 87.70% (n = 1,000) ([END_TO_END_MASTER.md](https://github.com/Gedipudidarshani/KisanNetra/blob/main/END_TO_END_MASTER.md)).
* `ONNX` `MobileNetV3` `ESP32` `Edge AI`

#### Open source

##### 9. [`kllm`](https://github.com/SANTHAN-KUMAR/kllm) — contributor
* **2 merged PRs:** [#20](https://github.com/SANTHAN-KUMAR/kllm/pull/20) one-click setup for Aider, and [#18](https://github.com/SANTHAN-KUMAR/kllm/pull/18) portable Python check in `test_best_of_n_attempts`. Further PRs (Telugu quick-start docs, SDK examples) are open.

---

### 🗺️ Experience & Engineering Milestones

| Date | Milestone | Impact |
| :--- | :--- | :--- |
| **Dec 2026** | 🚗 **Incoming Engineering Intern — Stellantis (EIA Dept)** | Selected for a 6-month on-site engineering internship in Enterprise Information & Analytics in Chennai. |
| **Dec 2026** | 🏆 **Top 10 Finalist — Diwali Hacks (Voice: Listen & Act)** | Built RESQ 4.0, a 112 emergency call-taker co-pilot prototype (Tamil/English text intake, incident continuity). |
| **Nov 2026** | 🥉 **3rd Place (APAC Region) — IBM Z Datathon 2026** | Awarded $500 APAC prize for AI Innovation (Team BIG IRON 2.0) for building VEXORA on IBM LinuxONE. |
| **Apr 2026** | 🎖️ **IBM Systems Development Lab (ISDL), Bengaluru** | Invited to present Team BIG IRON's cardiac MRI AI architecture to IBM engineering leads. |
| **2025** | 🥈 **2nd Place — IBM Z Datathon 2025** | National runner-up (Chennai In-Person Track) with Team BIG IRON for clinical MRI decision support. |
| **2025** | 🎓 **GPU Programming & NPTEL Certifications** | Completed Johns Hopkins CUDA Specialization (Coursera), NPTEL Data Analytics with Python & Infosys Java Foundation. |
| **2024** | 💻 **Front-End Developer Intern — Connect Infosystems** | Built and debugged modular web interfaces using HTML, CSS, and Java components in Chennai. |

---

### 🛠️ Tech Stack

**Languages:**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

**AI / ML / Vision:**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EB5E28?style=flat-square&logo=xgboost&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini%20Live%20API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

**Backend, Streaming & Cloud:**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![IBM Cloud](https://img.shields.io/badge/IBM%20Cloud-054ADA?style=flat-square&logo=ibmcloud&logoColor=white)
![IBM LinuxONE](https://img.shields.io/badge/IBM%20LinuxONE-052FAD?style=flat-square&logo=ibm&logoColor=white)
![Linux](https://img.shields.io/badge/WSL%20Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)

---

### 💡 Why Work With Me

| 🏆 Battle-Tested Execution | 🔬 Research + Production | ⚙️ End-to-End Ownership | 📈 Strong Fundamentals |
| :--- | :--- | :--- | :--- |
| IBM Z Datathon 2nd place (2025) and 3rd APAC (2026), Diwali Hacks Top 10 finalist, and IBM ISDL presenter, all under hackathon deadlines. | Research-paper writing (paper statuses: see projects above) and custom PyTorch architectures; I check my own claims and publish the corrections. | From PyTorch model training to FastAPI services, ONNX edge deployments and Streamlit dashboards (per-project roles above). | 9.17 CGPA (Rank 4 in AI & DS) paired with consistent DSA practice in Java and Python. |

---

### 📊 GitHub Activity

<div align="center">
  <img height="165em" src="https://github-readme-stats.vercel.app/api?username=Gedipudidarshani&show_icons=true&theme=tokyonight&hide_border=true" />
  <img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Gedipudidarshani&layout=compact&theme=tokyonight&hide_border=true" />
</div>

---

<div align="center">
  <i>Building intelligent systems that are explainable, resilient, and ready for the real world • <a href="https://gedipudidarshani.vercel.app/">gedipudidarshani.vercel.app</a></i>
</div>

<sub>Last updated: 2026-12-08. Claims link to files in the referenced repositories; items marked [FILL] are awaiting owner confirmation.</sub>
