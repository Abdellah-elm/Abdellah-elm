<!-- GitHub profile README · Abdellah Elmlih -->

<h1 align="center">Abdellah Elmlih</h1>

<p align="center">
  <strong>AI & Software Engineer · Quantum Machine Learning Researcher</strong><br>
  4th-year Computer Engineering student at EMSI · Casablanca, Morocco
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/abdellah-elmlih-09793b265/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://doi.org/10.1109/ICTAI70596.2026.0027"><img alt="IEEE publication" src="https://img.shields.io/badge/IEEE-Research%20Paper-00629B?style=flat-square&logo=ieee&logoColor=white"></a>
  <a href="https://layvay-guard-rag.hf.space/"><img alt="GuardRAG live demo" src="https://img.shields.io/badge/GuardRAG-Live%20Demo-FFD21E?style=flat-square&logo=huggingface&logoColor=black"></a>
  <a href="mailto:abdellahelmlih@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-Contact-555555?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

<p align="center">
  I build reliable AI systems, from model inference and retrieval to deployment and evaluation.<br>
  My research investigates what makes quantum machine learning models work — and when classical methods can reproduce their behavior.
</p>

---

<table>
  <tr>
    <td align="center" width="33%">
      <b>IEEE ICTAI 2026</b><br>
      First-author research publication<br>
      <a href="https://doi.org/10.1109/ICTAI70596.2026.0027">Read paper</a>
    </td>
    <td align="center" width="33%">
      <b>4.3× throughput</b><br>
      LLM inference vs. naive baseline on T4<br>
      <a href="https://github.com/Abdellah-elm/velox">Velox</a>
    </td>
    <td align="center" width="33%">
      <b>213 questions</b><br>
      Evaluated on a live RAG deployment<br>
      <a href="https://github.com/Abdellah-elm/guard_RAG">GuardRAG</a>
    </td>
  </tr>
</table>

## Research & publications

### Published — IEEE ICTAI 2026

**Does a Quantum Kernel Need Its Entanglement? A Reusable Test, with a ZZ Case Study across Clinical Data**

Abdellah Elmlih, Zineb Hidila, Mohamed Tabaa

A reusable experimental framework for testing whether entanglement contributes meaningfully to quantum kernel behavior, with a ZZ feature-map case study across clinical datasets.

[IEEE paper · DOI](https://doi.org/10.1109/ICTAI70596.2026.0027)

### Ongoing research

- **Quantum kernel dequantization:** deterministic classical evaluation of canonical full-entanglement ZZ feature maps at fixed repetition depth. [Reproducibility notebooks and numerical validation](https://github.com/Abdellah-elm/ZZFEATUREMAP).
- **Quantum model interpretability:** counterfactual locality audits and interventions to investigate what individual quantum measurements contribute to model behavior.
- **Hybrid quantum-classical learning:** experimental comparisons, ablations, and classical baselines using Qiskit, PennyLane, and PyTorch.

## Selected projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Abdellah-elm/guard_RAG">GuardRAG ↗</a></h3>
      <p><strong>Reliable retrieval-augmented generation</strong></p>
      <p>A production-oriented assistant over Qiskit and IBM Quantum documentation, with hybrid retrieval, reranking, PII redaction, faithfulness checks, model routing, semantic caching, and end-to-end observability.</p>
      <p><strong>Results:</strong> 84.6% Recall@5 on 130 retrieval questions; 0 fabricated answers on 20 out-of-scope probes.</p>
      <p><sub>FastAPI · Qdrant · Groq · Langfuse · Redis · Docker</sub></p>
      <a href="https://github.com/Abdellah-elm/guard_RAG">Source</a> · <a href="https://layvay-guard-rag.hf.space/">Live demo</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Abdellah-elm/velox">Velox ↗</a></h3>
      <p><strong>LLM inference engine from scratch</strong></p>
      <p>Manual KV caching, static and continuous batching, block-based memory management, an OpenAI-compatible streaming API, and Prometheus metrics. Integrated as an optional GuardRAG backend.</p>
      <p><strong>Results:</strong> 146.2 tokens/s vs. a 33.9 tokens/s naive baseline (Qwen2.5-0.5B, T4, batch size 4).</p>
      <p><sub>PyTorch · Transformers · FastAPI · Prometheus · CUDA</sub></p>
      <a href="https://github.com/Abdellah-elm/velox">Source & benchmarks</a>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3><a href="https://github.com/Abdellah-elm/AEGISQ">AEGIS-Q ↗</a></h3>
      <p><strong>Adaptive post-quantum cryptography</strong></p>
      <p>A research prototype for adaptive ML-KEM security-level selection, with threat detection, controlled simulation, and NSL-KDD validation.</p>
      <p><strong>Award:</strong> Winner, EMSI Inventors Cup (EIC-V2), 2026.</p>
      <p><sub>Python · Machine learning · Qiskit · Post-quantum cryptography</sub></p>
      <a href="https://github.com/Abdellah-elm/AEGISQ">Source & methodology</a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/Abdellah-elm/HQCNN">HQCNN ↗</a></h3>
      <p><strong>Hybrid quantum-classical neural network</strong></p>
      <p>A reproduction of a medical-image architecture combining a classical CNN with a 4-qubit variational quantum circuit, evaluated using PathMNIST.</p>
      <p><sub>PyTorch · PennyLane · MedMNIST</sub></p>
      <a href="https://github.com/Abdellah-elm/HQCNN">Implementation</a>
    </td>
  </tr>
</table>

**More work:** [QSVM — quantum kernel pipeline](https://github.com/Abdellah-elm/QSVM) · [QCNN — quantum convolutional networks](https://github.com/Abdellah-elm/QCNN) · [EventShop — Django application](https://github.com/Abdellah-elm/EventShop) · [All repositories](https://github.com/Abdellah-elm?tab=repositories)

## Experience

| Role | Focus |
| :--- | :--- |
| **AI & Software Engineer — Junk Away**<br>Montréal, Canada (remote) · Nov 2026 – Present | Developing business software and AI-assisted workflows, including pricing estimation, operational automation, and logistics optimization. |
| **Research Intern — LPRI, EMSI**<br>Casablanca · Feb 2026 – Present | Researching quantum machine learning, quantum kernel evaluation, hybrid models, and rigorous experimental methodology. |
| **Software Developer Intern — Pragmatic Consulting**<br>Aug 2024 & Jul 2025 | Built a football analytics platform and developed Python applications, API integrations, and n8n workflow automation. |

## Education & recognition

**EMSI — Computer Engineering (5-year engineering degree)**  
2023–2028 (expected) · Fourth year

- Ranked first during the preparatory cycle; annual average of **16.77/20** in the third year.
- **Winner — EMSI Inventors Cup (EIC-V2)**, 2026, for AEGIS-Q.
- **Co-organizer — Qiskit Fall Fest EMSI 2026**, including technical workshops and a 36-hour hackathon.
- **National Biology Olympiad finalist — 4th place nationally**.
- Admitted to the **Algoverse AI Research Program** with a 30% scholarship.
- Selected training: DeepLearning.AI deep learning coursework, Mathematics for Machine Learning and Data Science, and DevOps Mastery.

## Technical skills

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
  <img alt="Qiskit" src="https://img.shields.io/badge/Qiskit-6929C4?style=flat-square&logo=qiskit&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
</p>

| Area | Tools & methods |
| :--- | :--- |
| **AI & ML** | PyTorch, scikit-learn, Transformers, RAG, model evaluation, inference optimization |
| **Quantum computing** | Qiskit, PennyLane, quantum kernels, variational circuits, hybrid models |
| **Software engineering** | Python, Java, JavaScript, FastAPI, Django, Node.js, REST APIs, Git |
| **Data & infrastructure** | PostgreSQL, Qdrant, Redis, Docker, Linux, Langfuse, Prometheus |

## Technical writing

- [From Pre-trained Weights to Live on Anyone's Phone: How I Built a Complete AI Stack](https://medium.com/@abdellahelmlih/from-pre-trained-weights-to-live-on-anyones-phone-how-i-built-a-complete-ai-stack-as-a-3rd-year-5d76b234bb35) — GuardRAG and Velox, architecture and engineering decisions.
- [Post-quantum encryption shipped in 2024. Deciding how much of it to use is the part nobody solved.](https://medium.com/p/fc662fc0de7c?postPublishedType=initial) — the motivation and design behind AEGIS-Q.

---

<p align="center">
  <a href="https://www.linkedin.com/in/abdellah-elmlih-09793b265/">LinkedIn</a> ·
  <a href="mailto:abdellahelmlih@gmail.com">Email</a> ·
  <a href="https://github.com/Abdellah-elm?tab=repositories">Repositories</a>
</p>
