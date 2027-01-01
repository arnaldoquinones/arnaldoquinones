# Arnaldo Quiñones

**AI / Generative Systems Specialist** — Secretaría de Seguridad, Municipio de Pilar, Buenos Aires, Argentina
Building production RAG systems for institutional document intelligence.
Instructor in applied AI · MSc candidate in Artificial Intelligence, UBA (LSE–FIUBA)

---

## What I work on

I design and run retrieval-augmented generation systems in a real public-sector environment — where the documents are messy, the answers have to be traceable, and there is no tolerance for a model that invents things.

My working rule on every project: **no module ships without a metric.** Effectiveness first, efficiency second. No patches.

---

## Selected work

### Sentinel / ARIA — institutional document intelligence *(private repository)*

A RAG system over the organizational and functional manuals of a municipal security secretariat, in production on Google Cloud.

- **Hybrid retrieval**: BM25 + dense vectors fused with Reciprocal Rank Fusion, over a FAISS index
- **Embeddings**: BGE-M3 (8192 tokens, 1024 dims), adopted after benchmarking against `nomic-embed-text` and `text-embedding-3-small`
- **Generation**: GPT-4o-mini, with the conversation-condense step removed after measuring that it contaminated queries
- **Chunking**: custom RAPTOR-style hierarchical chunker (199 L1 + 5 L2 + 1 L3), 99.7% paragraph coverage
- **Knowledge graph**: Neo4j Aura, 196 roles and ~115k relationships, modelled for structural queries
- **Evaluation**: RAGAS ≈ 0.80 — faithfulness 0.817, context precision 0.850, answer relevancy 0.700
- **Regression discipline**: three smoke-test suites (metadata, conversational, hybrid) run after every change

One result worth stating plainly: I fine-tuned BGE-M3 three times and **every run measured worse than the base model** (best delta −0.25). I kept the base model and moved the effort elsewhere. Measuring a negative result and acting on it is part of the job.

Current front: improving retrieval precision without adding dependencies — LangChain, FAISS, BM25, BGE-M3 and GPT-4o-mini only, no paid rerank APIs.

### VIRGILIO — self-adaptive document ingestion *(in design)*

Generalising what Sentinel learned the hard way: a chunking system that diagnoses a document before deciding how to split it. Architecture is Diagnosis → Strategy → Chunking → Evaluation + Autocorrection, with Sentinel's rule-based behaviour acting as the seed teacher for the training set.

### DataChat Pro — natural language to SQL *(private repository)*

A Streamlit application that answers questions about spreadsheets and databases in plain Spanish.

The anti-hallucination design is the point: **the LLM writes the SQL, SQLite computes the number, and only then does the LLM phrase the answer.** The model never produces a figure itself. Two separate LLM roles — one classifies and reformulates the question with conversation history, the other emits clean SQL.

### Institutional BI platform — Power BI + Python ETL

Two production Power BI models covering institutional indicators and operational management (fleet, personnel, repairs, budget execution).

Behind them, `MIGRADOR` — a ~1,200-line Python ETL that reads a master workbook and keeps 15–17 satellite files in sync, with incremental writes that freeze historical data, formula-cell masking via openpyxl, and a documented audit of its own failure modes.

Public templates, with all data removed for confidentiality:
[`control_kpis`](https://github.com/arnaldoquinones/control_kpis) · [`calendario_organizacional`](https://github.com/arnaldoquinones/calendario_organizacional) · [`control_gestion_presupuestaria`](https://github.com/arnaldoquinones/control_gestion_presupuestaria)

---

## Teaching

Instructor at **Instituto INA**, designing and delivering technical courses:

- Modelado de Sistemas de IA
- Estadística y Probabilidad para Programadores
- Técnicas de Procesamiento del Habla para IA
- Seminar: *Inteligencia Artificial — del uso técnico a la responsabilidad ética*

Previously taught Accounting Systems at **Universidad de Buenos Aires**.

I build my own teaching material, including an interactive 3D Transformer walkthrough (Three.js) that takes a sentence through embedding, attention, feed-forward and autoregressive generation, and puts nano-GPT, GPT-2, GPT-3.5 and Llama 3.1 405B side by side at real scale.

---

## Stack

**Comfortable in production**
Power BI (DAX, Power Query, data modelling) · RAG architecture and evaluation · prompt engineering · LangChain · FAISS · Neo4j · Google Cloud (Compute Engine) · Streamlit · Reflex

**Working level**
Python (ETL, RAG pipelines, application code) · SQL · Docker · Git · Linux / WSL2

**Evaluation and tooling**
RAGAS · BGE-M3 · OpenAI API · openpyxl / pandas

---

## Background

Licensed **Business Administrator** (Universidad de Buenos Aires) with 15+ years in banking analytics at **ICBC**, in administrative and commercial roles, reporting and operational analysis.

That history is the reason I work well on institutional problems: I have sat on the side that has to use the report, not just build it. The move into AI engineering was deliberate, and everything above was built after it.

---

## Contact

[LinkedIn](https://www.linkedin.com/in/apquinones/) · Buenos Aires, Argentina · open to roles in AI engineering, RAG systems and applied AI instruction
