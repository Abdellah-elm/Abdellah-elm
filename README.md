
<!-- Abdellah Elmlih | Research & Engineering Portfolio -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:050B18,50:10284B,100:1F6FEB&height=230&section=header&text=Abdellah%20Elmlih&fontSize=48&fontColor=EAF2FF&fontAlignY=35&desc=AI%20ENGINEERING%20%2F%20QUANTUM%20ML%20RESEARCH&descSize=15&descAlignY=55&animation=fadeIn"/>

<p align="center">
  <a href="https://github.com/Abdellah-elm">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=3500&pause=1500&color=58A6FF&center=true&vCenter=true&width=750&lines=Building+AI+systems+that+work+beyond+the+notebook.;Researching+the+foundations+of+quantum+machine+learning.;From+scientific+experiments+to+production+systems." alt="Introduction"/>
  </a>
</p>

<p align="center">
  <strong>AI & Software Engineer at Junk Away</strong>
  <br>
  Research Intern at LPRI-EMSI · Computer Engineering, Fourth Year
  <br>
  Casablanca, Morocco
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/abdellah-elmlih-09793b265/">
    <img src="https://img.shields.io/badge/LINKEDIN-0D1117?style=for-the-badge&logo=linkedin&logoColor=58A6FF"/>
  </a>
  <a href="https://doi.org/10.1109/ICTAI70596.2026.0027">
    <img src="https://img.shields.io/badge/PUBLICATION-0D1117?style=for-the-badge&logo=ieee&logoColor=58A6FF"/>
  </a>
  <a href="https://layvay-guard-rag.hf.space/">
    <img src="https://img.shields.io/badge/LIVE_DEMO-0D1117?style=for-the-badge&logo=huggingface&logoColor=58A6FF"/>
  </a>
  <a href="mailto:abdellahelmlih@gmail.com">
    <img src="https://img.shields.io/badge/CONTACT-0D1117?style=for-the-badge&logo=gmail&logoColor=58A6FF"/>
  </a>
</p>

<br>

<table align="center" width="100%">
  <tr>
    <td align="center" width="33%">
      <h2>IEEE ICTAI</h2>
      <strong>2026</strong>
      <br><br>
      First-author publication
      <br>
      <a href="https://doi.org/10.1109/ICTAI70596.2026.0027">View research</a>
    </td>
    <td align="center" width="33%">
      <h2>4.3×</h2>
      <strong>Inference throughput</strong>
      <br><br>
      Measured on NVIDIA T4
      <br>
      <a href="https://github.com/Abdellah-elm/velox">View benchmarks</a>
    </td>
    <td align="center" width="33%">
      <h2>213</h2>
      <strong>Evaluation questions</strong>
      <br><br>
      Live RAG deployment
      <br>
      <a href="https://github.com/Abdellah-elm/guard_RAG">View system</a>
    </td>
  </tr>
</table>

---

## Research

I investigate the foundations of quantum machine learning, with an emphasis on understanding which mechanisms contribute to model behavior and when classical methods can reproduce their effects.

### Published Work

<table width="100%">
  <tr>
    <td width="100%">
      <sub>IEEE ICTAI 2026 · RESEARCH PUBLICATION</sub>
      <h3>Does a Quantum Kernel Need Its Entanglement? A Reusable Test, with a ZZ Case Study across Clinical Data</h3>
      <p><em>Abdellah Elmlih, Zineb Hidila, Mohamed Tabaa</em></p>
      <p>A reusable experimental framework for evaluating the contribution of entanglement in quantum kernels, with a ZZ feature-map case study across clinical datasets.</p>
      <a href="https://doi.org/10.1109/ICTAI70596.2026.0027">
        <img src="https://img.shields.io/badge/READ_PUBLICATION-1F6FEB?style=flat-square&logo=ieee&logoColor=white"/>
      </a>
    </td>
  </tr>
</table>

### Current Research

| Research Direction | Investigation |
| :--- | :--- |
| **Quantum Kernel Dequantization** | Deterministic classical evaluation of canonical full-entanglement ZZ feature maps at fixed repetition depth. |
| **Quantum Model Interpretability** | Counterfactual locality audits and interventions to investigate the contribution of individual quantum measurements. |
| **Hybrid Quantum-Classical Learning** | Controlled experiments, ablation studies and classical baselines for hybrid architectures. |

[Research reproducibility repository](https://github.com/Abdellah-elm/ZZFEATUREMAP)

---

## Selected Engineering Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <sub>LLM SYSTEMS · PRODUCTION AI</sub>
      <h2>GuardRAG</h2>
      <p>A reliable retrieval-augmented generation system over IBM Quantum and Qiskit documentation.</p>
      <p>Hybrid retrieval, cross-encoder reranking, PII redaction, faithfulness evaluation, dynamic model routing, semantic caching and end-to-end observability.</p>
      <p>
        <strong>84.6%</strong> Recall@5 on 130 retrieval questions<br>
        <strong>0/20</strong> fabricated answers on out-of-scope probes
      </p>
      <p><sub>FastAPI / Qdrant / Groq / Langfuse / Redis / Docker</sub></p>
      <a href="https://github.com/Abdellah-elm/guard_RAG">
        <img src="https://img.shields.io/badge/REPOSITORY-0D1117?style=flat-square&logo=github"/>
      </a>
      <a href="https://layvay-guard-rag.hf.space/">
        <img src="https://img.shields.io/badge/LIVE_SYSTEM-1F6FEB?style=flat-square"/>
      </a>
    </td>
    <td width="50%" valign="top">
      <sub>ML SYSTEMS · INFERENCE ENGINEERING</sub>
      <h2>Velox</h2>
      <p>An LLM inference engine implemented from scratch to investigate the engineering mechanisms behind scalable model serving.</p>
      <p>KV caching, continuous batching, block-based memory management, streaming through an OpenAI-compatible API and Prometheus monitoring.</p>
      <p>
        <strong>146.2 tokens/s</strong> vs. 33.9 tokens/s baseline<br>
        <strong>4.3× throughput</strong> on NVIDIA T4, batch size 4
      </p>
      <p><sub>PyTorch / Transformers / CUDA / FastAPI / Prometheus</sub></p>
      <a href="https://github.com/Abdellah-elm/velox">
        <img src="https://img.shields.io/badge/REPOSITORY-0D1117?style=flat-square&logo=github"/>
      </a>
      <a href="https://github.com/Abdellah-elm/velox#benchmark-results-t4--qwen25-05b-instruct--float16">
        <img src="https://img.shields.io/badge/BENCHMARKS-1F6FEB?style=flat-square"/>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub>APPLIED RESEARCH · POST-QUANTUM SECURITY</sub>
      <h2>AEGIS-Q</h2>
      <p>An adaptive post-quantum cryptography research framework for dynamic ML-KEM security-level selection.</p>
      <p>Machine learning-based threat detection, controlled simulation and NSL-KDD validation.</p>
      <p><strong>Winner — EMSI Inventors Cup, EIC-V2 (2026)</strong></p>
      <p><sub>Python / Machine Learning / Cryptography / Qiskit</sub></p>
      <a href="https://github.com/Abdellah-elm/AEGISQ">
        <img src="https://img.shields.io/badge/REPOSITORY-0D1117?style=flat-square&logo=github"/>
      </a>
    </td>
    <td width="50%" valign="top">
      <sub>QUANTUM MACHINE LEARNING · COMPUTER VISION</sub>
      <h2>HQCNN</h2>
      <p>A reproduction of a hybrid quantum-classical architecture combining a convolutional neural network and a 4-qubit variational quantum circuit.</p>
      <p>Experimental implementation for medical-image classification on PathMNIST.</p>
      <p><sub>PyTorch / PennyLane / MedMNIST</sub></p>
      <a href="https://github.com/Abdellah-elm/HQCNN">
        <img src="https://img.shields.io/badge/REPOSITORY-0D1117?style=flat-square&logo=github"/>
      </a>
    </td>
  </tr>
</table>

<details open>
  <summary><strong>Repository Showcase</strong></summary>
  <br>

  <p align="center">
    <a href="https://github.com/Abdellah-elm/guard_RAG">
      <img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=Abdellah-elm&repo=guard_RAG&theme=github_dark&bg_color=0D1117&title_color=58A6FF&text_color=8B949E&icon_color=58A6FF&hide_border=true"/>
    </a>
    <a href="https://github.com/Abdellah-elm/velox">
      <img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=Abdellah-elm&repo=velox&theme=github_dark&bg_color=0D1117&title_color=58A6FF&text_color=8B949E&icon_color=58A6FF&hide_border=true"/>
    </a>
  </p>

  <p align="center">
    <a href="https://github.com/Abdellah-elm/ZZFEATUREMAP">
      <img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=Abdellah-elm&repo=ZZFEATUREMAP&theme=github_dark&bg_color=0D1117&title_color=58A6FF&text_color=8B949E&icon_color=58A6FF&hide_border=true"/>
    </a>
    <a href="https://github.com/Abdellah-elm/AEGISQ">
      <img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=Abdellah-elm&repo=AEGISQ&theme=github_dark&bg_color=0D1117&title_color=58A6FF&text_color=8B949E&icon_color=58A6FF&hide_border=true"/>
    </a>
  </p>

  <p align="center">
    <a href="https://github.com/Abdellah-elm/HQCNN">
      <img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=Abdellah-elm&repo=HQCNN&theme=github_dark&bg_color=0D1117&title_color=58A6FF&text_color=8B949E&icon_color=58A6FF&hide_border=true"/>
    </a>
    <a href="https://github.com/Abdellah-elm/EventShop">
      <img width="49%" src="https://github-readme-stats.vercel.app/api/pin/?username=Abdellah-elm&repo=EventShop&theme=github_dark&bg_color=0D1117&title_color=58A6FF&text_color=8B949E&icon_color=58A6FF&hide_border=true"/>
    </a>
  </p>

</details>

<p align="center">
  <a href="https://github.com/Abdellah-elm?tab=repositories">
    <img src="https://img.shields.io/badge/EXPLORE_ALL_REPOSITORIES-1F6FEB?style=for-the-badge&logo=github"/>
  </a>
</p>

---

## Experience

**AI & Software Engineer — Junk Away**  
`NOV 2026 — PRESENT` · Montréal, Canada · Remote

Developing business software and AI-assisted systems for pricing estimation, workflow automation and logistics optimization.

**Research Intern — LPRI-EMSI**  
`FEB 2026 — PRESENT` · Casablanca, Morocco

Researching quantum machine learning, quantum kernel evaluation, hybrid architectures and experimental reproducibility.

**Software Developer Intern — Pragmatic Consulting**  
`AUG 2024 / JUL 2025` · Casablanca, Morocco

Development of a football analytics platform, Python applications, API integrations and n8n workflow automation.

---

## Education & Recognition

**EMSI — Computer Engineering**

2023–2028 (Expected) · Fourth Year

| Year | Recognition |
| :--- | :--- |
| 2026 | First-author publication — IEEE ICTAI |
| 2026 | Winner — EMSI Inventors Cup (EIC-V2) |
| 2026 | Co-organizer — Qiskit Fall Fest EMSI |
| — | Algoverse AI Research Program admission with a 30% scholarship |
| — | National Biology Olympiad finalist — 4th place nationally |

<details>
  <summary><strong>Selected Training</strong></summary>

  - DeepLearning.AI — Deep Learning Coursework
  - Mathematics for Machine Learning and Data Science
  - DevOps Mastery

</details>

---

## Technical Expertise

<table width="100%">
  <tr>
    <td align="center" width="50%">
      <strong>AI & MACHINE LEARNING</strong>
      <br><br>
      <img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn&theme=dark"/>
      <br>
      <sub>LLMs · RAG · Model Evaluation · Inference</sub>
      <br><br>
    </td>
    <td align="center" width="50%">
      <strong>QUANTUM COMPUTING</strong>
      <br><br>
      <img src="https://img.shields.io/badge/Qiskit-6929C4?style=for-the-badge&logo=qiskit"/>
      <img src="https://img.shields.io/badge/PennyLane-0D1117?style=for-the-badge"/>
      <br>
      <sub>Quantum Kernels · Variational Circuits · QML</sub>
      <br><br>
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>SOFTWARE ENGINEERING</strong>
      <br><br>
      <img src="https://skillicons.dev/icons?i=java,js,fastapi,django,nodejs,react&theme=dark&perline=6"/>
      <br>
      <sub>Backend Engineering · APIs · Applications</sub>
      <br><br>
    </td>
    <td align="center">
      <strong>DATA & INFRASTRUCTURE</strong>
      <br><br>
      <img src="https://skillicons.dev/icons?i=postgres,redis,docker,linux,git,prometheus&theme=dark&perline=6"/>
      <br>
      <sub>Databases · Deployment · Observability</sub>
      <br><br>
    </td>
  </tr>
</table>

---

## Development Analytics

<p align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Abdellah-elm&theme=github_dark" alt="GitHub Contribution Analytics"/>
</p>

<p align="center">
  <img width="49%" src="https://github-readme-stats.vercel.app/api?username=Abdellah-elm&show_icons=true&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9&icon_color=58A6FF&ring_color=1F6FEB"/>
  <img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Abdellah-elm&layout=compact&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9"/>
</p>

<p align="center">
  <img width="100%" src="https://streak-stats.demolab.com/?user=Abdellah-elm&theme=github-dark-blue&hide_border=true&background=0D1117&ring=1F6FEB&fire=58A6FF&currStreakLabel=58A6FF" alt="GitHub Contribution Streak"/>
</p>



<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Abdellah-elm/Abdellah-elm/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Abdellah-elm/Abdellah-elm/output/github-snake.svg"/>
    <img width="100%" alt="Animated Contribution Graph" src="https://raw.githubusercontent.com/Abdellah-elm/Abdellah-elm/output/github-snake.svg"/>
  </picture>
</p>

<details>
  <summary><strong>Detailed Development Statistics</strong></summary>
  <br>

  <p align="center">
    <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Abdellah-elm&theme=github_dark"/>
    <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Abdellah-elm&theme=github_dark"/>
  </p>

  <p align="center">
    <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Abdellah-elm&theme=github_dark"/>
    <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=Abdellah-elm&theme=github_dark&utcOffset=1"/>
  </p>

</details>

---

## Technical Writing

<table width="100%">
  <tr>
    <td>
      <sub>AI ENGINEERING</sub>
      <h3><a href="https://medium.com/@abdellahelmlih/from-pre-trained-weights-to-live-on-anyones-phone-how-i-built-a-complete-ai-stack-as-a-3rd-year-5d76b234bb35">From Pre-trained Weights to Live on Anyone's Phone</a></h3>
      <p>Building a complete AI stack, from inference engineering to reliable RAG deployment.</p>
      <sub>GuardRAG · Velox</sub>
    </td>
  </tr>
  <tr>
    <td>
      <sub>POST-QUANTUM COMPUTING</sub>
      <h3><a href="https://medium.com/p/fc662fc0de7c?postPublishedType=initial">Post-quantum encryption shipped in 2024. Deciding how much of it to use is the part nobody solved.</a></h3>
      <p>The technical motivation and architecture behind adaptive post-quantum cryptography.</p>
      <sub>AEGIS-Q</sub>
    </td>
  </tr>
</table>

---

## Global Reach

<p align="center">
  <a href="https://mapmyvisitors.com/web/1c0ij">
    <img width="65%" src="https://mapmyvisitors.com/map.png?d=9jTjR5ya1AWlZPJ3HNhJIX_99iE64RCv9DDhboelT8E&cl=ffffff"/>
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Abdellah-elm&style=flat-square&color=1F6FEB&label=PROFILE+VIEWS"/>
  <img src="https://img.shields.io/github/followers/Abdellah-elm?style=flat-square&color=1F6FEB&label=FOLLOWERS"/>
</p>

<br>

<p align="center">
  <strong>Research rigor. Engineering depth. Real-world impact.</strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/abdellah-elmlih-09793b265/">LinkedIn</a>
  &nbsp; | &nbsp;
  <a href="mailto:abdellahelmlih@gmail.com">Email</a>
  &nbsp; | &nbsp;
  <a href="https://github.com/Abdellah-elm?tab=repositories">GitHub</a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:050B18,50:10284B,100:1F6FEB&height=120&section=footer"/>
