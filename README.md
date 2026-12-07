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

> 🌐 **[Live Engineering Portfolio & Resume](https://gedipudidarshani.vercel.app/)** • 🏆 **2× IBM Z Datathon Winner ('25 & '26)** • 🎓 **9.17 CGPA (Dept. Rank 4)** • 🚗 **Incoming Intern @ Stellantis** • 🛰️ **Physics-Guided GenAI** • ⚡ **Kafka & Outbox Systems**

---

### 📖 The Story

I started with a simple question: *why do promising ML models break when moved from clean datasets to messy real-world environments?* That curiosity pulled me from foundational Python and Java problem-solving into **physics-guided generative models, clinical vision-language systems, and fault-tolerant data pipelines**.

With **Team BIG IRON**, I placed **2nd in the IBM Z Datathon 2025** (Chennai In-Person Track) for building an explainable cardiac MRI diagnostic platform—earning an invitation to present our architecture at the **IBM Systems Development Lab (ISDL)** in Bengaluru—and followed it up in **2026** by securing **3rd Place in the APAC Region ($500 prize)** with `VEXORA (FlowGuard)`. Across research and production builds, I focus on three lanes: **remote sensing colorization (`GeoColor-AI` — IEEE)**, **clinical multimodal transformers (`EndoScan-VLM` — Springer)**, and **event-driven enterprise backends (`SyncKar`)**.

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
| Homomorphic Despeckling · ResNet-18 FiLM · Latent Diffusion · OpenCV · PyTorch | Vision Transformers (ViT) · BioClinicalBERT · MobileNetV2 · Grad-CAM | Apache Kafka · PostgreSQL Outbox · Redis · FastAPI · IBM Db2 & Cloud | Multi-Agent Guardrails · XGBoost · TreeSHAP · IBM LinuxONE · AML Graph Tracing |
| *Translating noisy sensor signals into actionable imagery.* | *Explainable diagnostics where false negatives cost lives.* | *Zero-data-loss event streaming with tamper-evident audit logs.* | *Evidence-grounded reasoning and real-time anomaly detection at scale.* |

---

### 🚀 Featured Systems

#### 1. [`GeoColor-AI-SAR-Colorization`](https://github.com/Gedipudidarshani/GeoColor-AI-SAR-Colorization) — 📄 IEEE Conference Paper
**Physics-Guided SAR-to-Optical Colorization with Radiometry-Preserving Despeckling**
* Translates grayscale Sentinel-1 Synthetic Aperture Radar (SAR) imagery into realistic optical RGB reconstructions using multiplicative speckle priors (E[F] = 1) and terrain FiLM conditioning, achieving **14.33 dB PSNR** (+1.75 dB over Pix2Pix, Wilcoxon p = 0.013) across 600 unseen test tiles on a strict scene-level split.
* `PyTorch` `Radar Physics` `ResNet-18 FiLM` `OpenCV` `Streamlit`

#### 2. [`Explainable-Fund-Flow-Tracing-for-Fraud-Detection`](https://github.com/Gedipudidarshani/Explainable-Fund-Flow-Tracing-for-Fraud-Detection) — 🥉 3rd Place APAC, IBM Z Datathon 2026
**VEXORA (FlowGuard) — Real-Time AML Transaction Graph Engine on IBM LinuxONE**
* Detects multi-hop money laundering rings using a 186-feature **IBM Snap ML + XGBoost** pipeline on IBM LinuxONE (s390x Telum zDNN) at **86 ms p50 latency** (0.749 PR-AUC), synced with watsonx.ai Runtime (200/200 decision parity) and watsonx.governance.
* `IBM LinuxONE` `Snap ML` `XGBoost` `TreeSHAP` `watsonx`

#### 3. [`SyncKar-AI4BHARAT`](https://github.com/Gedipudidarshani/SyncKar-AI4BHARAT) — AI for Bharat Hackathon
**Bidirectional Event-Driven Interoperability Layer**
* Engineered for Karnataka's Single Window System using **Apache Kafka**, the **PostgreSQL Transactional Outbox pattern**, **Redis idempotency keys**, and **BSA 2023-compliant SHA-256 hash-chained audit ledgers** for tamper-proof state synchronization.
* `Python` `Apache Kafka` `PostgreSQL` `Redis` `FastAPI`

#### 4. `RESQ-4.0` — 🏆 Top 10 Finalist, Diwali Hacks
**Multimodal 112 Emergency Call-Taker Co-Pilot** (Live Demo · Video)
* Human-in-the-loop AI dispatcher supporting real-time Tamil, English, and Tanglish voice intake via **Gemini Live API**, 15-minute geospatial duplicate clustering, and multi-agency Telegram routing (**100% classification & routing accuracy** across 30 multilingual calls at 2.2 s median latency).
* `Gemini Live API` `FastAPI` `Lyzr` `BAND.ai` `SSE`

#### 5. [`AI-Powered-Heart-MRI-Classification-for-Clinical-Decision-Support-1`](https://github.com/Gedipudidarshani/AI-Powered-Heart-MRI-Classification-for-Clinical-Decision-Support-1) — 🥈 2nd Place, IBM Z Datathon 2025
**Explainable Cardiac MRI Triage Platform** (Demo Video)
* Combines **MobileNetV2** classification with **Grad-CAM** & **Integrated Gradients** saliency heatmaps in under 2 seconds per scan, backed by **Flask**, **IBM Db2**, and **IBM Cloud Object Storage**; presented live at IBM ISDL Bengaluru.
* `TensorFlow` `Keras` `Grad-CAM` `Flask` `IBM Db2` `IBM Cloud`

#### 6. `EndoScan-VLM` (Springer Paper), `KisanNetra` (SIH '26) & `ring-trace` (K! Hacks 4.0)
* **EndoScan-VLM** *(Springer Publication)*: Multimodal Vision-Language Model fusing **ViT** imaging encoders with **BioClinicalBERT** clinical text (**92.5% accuracy**, **93.8% sensitivity**, **91.2% specificity**).
* **KisanNetra** *(SIH 2026)*: Offline-first Edge-AI paddy disease & pest sentinel deployed with 5.8 MB FP32 **ONNX MobileNetV3** models and **ESP32** soil telemetry (**94.98% pest accuracy**).
* **RingTrace** *(K! Hacks 4.0)*: Adversarial Prosecutor vs. Defender multi-agent AML compliance system with 5D deterministic evidence stress-testing (**100% rejection of fabricated citations**).

---

### 🗺️ Experience & Engineering Milestones

| Date | Milestone | Impact |
| :--- | :--- | :--- |
| **Dec 2026** | 🚗 **Incoming Engineering Intern — Stellantis (EIA Dept)** | Selected for a 6-month on-site engineering internship in Enterprise Information & Analytics in Chennai. |
| **Dec 2026** | 🏆 **Top 10 Finalist — Diwali Hacks (Voice: Listen & Act)** | Built and deployed RESQ 4.0, a live multilingual 112 emergency call-taker co-pilot. |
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
| 2× IBM Z Datathon winner ('25 & '26), Diwali Hacks Top 10 finalist, and IBM ISDL presenter under strict hackathon deadlines. | Comfortable writing Springer/IEEE papers and custom PyTorch architectures—or wiring Kafka & SQL outbox schemas. | From CUDA/PyTorch model training to FastAPI microservices, ONNX edge deployments, and Streamlit dashboards. | 9.17 CGPA (Rank 4 in AI & DS) paired with consistent DSA practice in Java and Python. |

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
