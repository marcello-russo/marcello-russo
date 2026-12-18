# Marcello Russo

Machine learning engineer, four years in production, the last year and a half on LLM infrastructure.
I build the parts around the model: routing, retrieval, evaluation, and the path from a commit to a
running service.

Portfolio: **[marrusso.dev](https://marrusso.dev)** · [Work](https://marrusso.dev/work/) · [CV](https://marrusso.dev/cv/)

Currently AI/ML engineer at Netcaring. I built the agentic DevOps and LLM routing stack there: an
agent that carries a ticket to a merged pull request, the skills the team installs to use it, and the
release pipeline that runs each project's tests before the image is built. Part of that work was on
site at Leonardo, deploying production automation systems with the plant's operators and its
production manager. Before that I co-founded a software studio and built its client applications,
including a navigation app for the Municipality of Argelato.

**Forenscribe** (since 2022) is a local-first forensic transcription product: speaker-attributed,
timecoded transcripts and DOCX/SRT export, with audio and models staying on the transcriber's
machine. It is in use by transcribers working with the Court and the Public Prosecutor's Office of
Naples. [Case study](https://marrusso.dev/work/forenscribe/)

## Selected work

| project | what it is | links |
|---|---|---|
| **Local Inference Lab** | A 30B-parameter MoE model and a tool-calling coding agent CPU-only on a laptop with a Quadro T2000 4 GB: partial GPU offload tested and rejected, public scripts, CSV and raw logs. | [code](https://github.com/marcello-russo/llm-local-benchmarks) · [case study](https://marrusso.dev/work/local-inference/) |
| **OntoSkills** | A compiler from natural language skills and documents to OWL 2/SHACL and a claim graph, with a Rust MCP runtime. | [code](https://github.com/mareasw/ontoskills) · [site](https://ontoskills.sh) · [case study](https://marrusso.dev/work/ontoskills/) |
| **OrchID OSR** | Master's thesis. Open-set recognition across six *Ophrys* species with a seventh held out: 2,192 training images, six architectures, one 4 GB GPU. | [code](https://github.com/marcello-russo/orchid-osr) · [demo](https://osr.marrusso.dev) |
| **KladML** | Training and experiment tracking for small teams: PyTorch through Accelerate, config as code, MLflow. Experimental; unmaintained since February 2026, archived on PyPI. | [code](https://github.com/marcello-russo/kladml) · [docs](https://docs.kladml.marrusso.dev) |

**In progress.** [ydontu.trade](https://ydontu.trade): a non-custodial trading platform with an
investment book of record, positions reconciled against the exchange, keys scoped to trading only.
Paper trading live; the public launch has not been announced.

**Private, described on request.** The Unified LLM Gateway in Rust: one OpenAI-compatible endpoint
with per-app keys, fair-share scheduling, a spend ledger and no silent fallback. MAGIS: a
multi-tenant IoT platform on a maintained Magistrala fork, with OPC-UA, Modbus and S7 collectors.
Aitinera: an MCP travel agent over 30+ supplier APIs. SENTINELLA: a driver-safety platform funded by PNRR through Cyber 4.0 ([project page](https://www.cyber40.it/en/sentinella-predictive-safety-platform-for-heavy-duty-vehicle-operators)), with glucose and CAN-bus models running on the edge. Registered in the Albo dei Consulenti Tecnici del Tribunale di Napoli. Technical
consultant to the court's expert at the Tribunale Militare di Napoli (2026): authenticated four
phone recordings with chain of custody and hash matching against the opposing expert's Cellebrite
extraction.

[marrusso.dev](https://marrusso.dev) · [LinkedIn](https://www.linkedin.com/in/mar-russo/) · [ontoskills.sh](https://ontoskills.sh)
