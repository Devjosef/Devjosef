<h1 align="center">Josef Röyem</h1>
<p align="center">
  <b>Backend Software Engineer · Malmö, Sweden</b><br>
  Data pipelines, risk engines and diagnostic tools. Built, deployed and maintained by one person.
</p>
<p align="center">
  <a href="https://josefr.dev">josefr.dev</a> ·
  <a href="https://josefr.dev/projects/">Projects</a> ·
  <a href="https://josefr.dev/posts/">Engineering notes</a> ·
  <a href="https://www.linkedin.com/in/josef-r%C3%B6yem-a491213b2/">LinkedIn</a>
</p>

### About

- Backend engineer working across data pipelines, risk and simulation tools, inspectable AI workflows and network diagnostics.
- Strongest in Python (FastAPI), TypeScript/Node.js, SQL (PostgreSQL, SQLite) and C++17, backed by CCNA-level networking fundamentals.
- Active in public troubleshooting and environment/tooling discussions (such as `nvm-sh` and Gradle).
- Focused on deterministic behavior, tests and explicit boundaries. Every project below documents its limits.
- Open to hybrid or on-site backend roles in the Öresund region (Malmö / Copenhagen).

### Selected work

| Project | What it is |
| --- | --- |
| [**Fondinsyn**](https://github.com/Devjosef/Fondinsyn) ([case study](https://josefr.dev/projects/fi/) · [overview](https://devjosef.github.io/Fondinsyn/)) | Auditable pipeline and explorer for Finansinspektionen's quarterly fund-holdings data: Python, PostgreSQL, dbt, Airflow, FastAPI, HTMX. Ingests `2,979,488` rows across `32` quarters (`2018Q4`–`2026Q3`); walkthrough video in Swedish. |
| [**Köpblick**](https://github.com/Devjosef/kopblick) ([live app](https://kopblick.onrender.com) · [case study](https://josefr.dev/projects/kopblick/)) | Monte Carlo housing-cost risk calculator for Swedish bostadsrätt buyers: C++17 core, FastAPI and zero-PII telemetry. |
| [**Shannon Entropy Market Analysis**](https://github.com/Devjosef/Shannon-Entropy) ([case study](https://josefr.dev/projects/shannon-entropy/)) | Exploratory C++17 and Python pipeline measuring rolling base-2 Shannon entropy of discrete price-move states (`HOLD`, `BUY`, `SELL`) against realized volatility and permutation controls on `BTCUSDT`, `ETHUSDT` and `SOLUSDT`. |
| [**NMPL Core**](https://github.com/Devjosef/NMPL-core) ([case study](https://josefr.dev/projects/nmpl/)) | Open-source packet-loss diagnostics: adaptive baselines and `mtr` path analysis that separates real loss from ICMP rate limiting. |
| [**Vibe-Guard**](https://github.com/Devjosef/vibe-guard) ([docs](https://devjosef.github.io/vibe-guard/)) | CLI scanner for secrets, insecure configuration and common vulnerabilities, with SARIF output. Available on npm and Homebrew. |
| [**Raglemetry**](https://github.com/Devjosef/Raglemetry) ([case study](https://josefr.dev/projects/raglemetry/)) | Local-first incident-diagnosis RAG system that checks every citation against retrieved context; built for local/on-demand runs rather than public hosting. |

### Tech stack

**Core (used in the projects above):** Python · TypeScript · JavaScript · SQL · C++17 · FastAPI · Node.js · PostgreSQL · SQLite · dbt · Apache Airflow · Docker · Terraform · HTMX · Git

**Also used (earlier and private projects):** React · Next.js · Vite · Tailwind CSS · Redis · MongoDB · NGINX · GraphQL · Kubernetes · Jenkins · GitLab CI · Jira · TensorFlow · Jupyter

---

<p align="center">
  <i>Notes on how these systems are built, and where they break: <a href="https://josefr.dev/posts/">josefr.dev/posts</a></i>
</p>
