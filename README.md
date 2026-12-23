# JusticeVerse AI
### A Hybrid Retrieval-Augmented Framework for Legal Research, Case Analytics & Precedent Recommendation

<p align="center">
  <strong>Making legal discovery more contextual, evidence-grounded, and explainable.</strong>
</p>

<p align="center">
  <img alt="Domain" src="https://img.shields.io/badge/Domain-Legal%20AI-243b53">
  <img alt="Approach" src="https://img.shields.io/badge/Approach-Hybrid%20RAG-5b4b8a">
  <img alt="Retrieval" src="https://img.shields.io/badge/Retrieval-Pinecone%20%2B%20Elasticsearch-0f766e">
  <img alt="API" src="https://img.shields.io/badge/API-FastAPI-009688">
  <img alt="Deployment" src="https://img.shields.io/badge/Deployment-Docker-2496ed">
</p>

JusticeVerse AI is an academic legal-technology project exploring how **hybrid information retrieval and Retrieval-Augmented Generation (RAG)** can support legal research, cross-case analytics, and precedent discovery. It is designed around Indian legal materials, where relevant evidence may depend on the wording of a query as well as exact case names, statutory provisions, courts, and dates.

The project brings three research workflows into one ecosystem: a natural-language legal research assistant, a case analytics module, and a precedent recommendation interface.

---

## Research paper

**Read the research paper:**  
[**JusticeVerse AI: A Hybrid Retrieval-Augmented Framework for Legal Research, Case Analytics, and Precedent Recommendation (PDF)**](Team_21_JusticeVerse_AI_Research_paper_Updated.pdf)

This six-page paper presents the system motivation, research gap, proposed architecture, retrieval and application workflow, prototype interfaces, evaluation framework, and limitations. It is the central technical write-up for this project.

**Research contribution at a glance**
- Combines semantic retrieval with keyword and metadata filtering for legal discovery.
- Connects research assistance, case analytics, and precedent recommendation in one application.
- Emphasizes evidence-grounded answers with traceable source passages.
- Describes a prototype and a planned evaluation framework rather than claiming completed benchmark validation.

See [Research Paper Overview](docs/RESEARCH_PAPER.md) for a concise guide to the paper.

---

## Contents

- [The problem](#the-problem)
- [Project objectives](#project-objectives)
- [Core capabilities](#core-capabilities)
- [System architecture](#system-architecture)
- [End-to-end workflow](#end-to-end-workflow)
- [Technology stack](#technology-stack)
- [Prototype and evaluation](#prototype-and-evaluation)
- [Research paper](#research-paper)
- [Project documents and resources](#project-documents-and-resources)
- [Team](#team)
- [Scope, limitations and future work](#scope-limitations-and-future-work)
- [Responsible use](#responsible-use)

## The problem

Legal research involves more than finding documents containing a particular word. Researchers and practitioners often need to locate passages that relate to a legal issue, identify the correct statutory provision, compare judgments, and understand how similar cases have been treated.

- **Keyword-only search** can miss conceptually relevant passages that use different wording.
- **Semantic-only search** can overlook exact case names, section numbers, or statutory references.
- **Fragmented workflows** make it difficult to move between legal question answering, cross-case analysis, and precedent discovery.
- **Untraceable generated answers** are risky in legal contexts where claims must be checked against source material.

JusticeVerse AI explores a combined retrieval and generation workflow intended to make legal discovery more useful and verifiable.

## Project objectives

1. Build a hybrid legal retrieval layer combining vector similarity with keyword and metadata filtering.
2. Support natural-language legal queries through a RAG-based research assistant.
3. Surface patterns and comparisons across retrieved judgments.
4. Retrieve potentially analogous precedents from a new case description.
5. Retain source metadata so users can trace generated explanations to supporting legal material.
6. Expose the workflows through asynchronous REST APIs and a modular, containerized application design.

## Core capabilities

### 1. Legal research assistant
Accepts natural-language legal questions and is designed to return concise AI-assisted explanations grounded in retrieved statutes and judicial passages. Source context is intended to remain available for verification and follow-up questions.

### 2. Case analytics
Explores patterns across groups of judgments, such as:
- Decisions associated with a legal provision.
- Trends in interpretation over time.
- Recurring legal issues and themes.
- Comparisons among retrieved groups of cases.

Analytics should be interpreted alongside the size and composition of the underlying source set.

### 3. Precedent recommendation
Accepts a case fact pattern and legal issues, retrieves potentially analogous judgments, and presents relevant precedents with supporting passages. The paper frames this as **research assistance**, not a deterministic prediction of how a court will decide a case.

### 4. Case explorer
Provides a searchable and filterable view of the prototype case collection, including case/topic, article, and year-oriented discovery.

## System architecture

The proposed architecture separates legal corpus ingestion, indexing and retrieval, orchestration, application workflows, and deployment.

```mermaid
flowchart TB
    U[User: Legal question or case facts] --> API[FastAPI Backend]
    API --> ORCH[LangChain Orchestration]

    ORCH --> VEC[Pinecone: Semantic Retrieval]
    ORCH --> LEX[Elasticsearch: Keyword + Metadata Search]
    CORPUS[(Legal Corpus: Statutes + Judgments)] --> VEC
    CORPUS --> LEX

    VEC --> FUSION[Hybrid Ranking and Evidence Selection]
    LEX --> FUSION
    FUSION --> CONTEXT[Retrieved Evidence + Source Metadata]
    CONTEXT --> LLM[Grounded Language Model Response]

    LLM --> RESEARCH[Legal Research Assistant]
    FUSION --> ANALYTICS[Case Analytics]
    FUSION --> PRECEDENT[Precedent Recommendation]
    RESEARCH --> OUT[Answer / Analysis / Precedents with Sources]
    ANALYTICS --> OUT
    PRECEDENT --> OUT

    subgraph Deployment
      DOCKER[Dockerized Application Components]
    end
    API -. packaged for deployment .-> DOCKER
```

The diagram summarizes the architecture described in the project materials. It is a conceptual view; exact service boundaries and deployment configuration should be confirmed against the implementation.

## End-to-end workflow

1. **Query intake:** The user submits a legal question or a new case description.
2. **Query understanding:** The orchestration layer interprets the request and identifies useful retrieval constraints.
3. **Semantic retrieval:** Pinecone is used for vector similarity search over embedded legal text.
4. **Lexical and metadata retrieval:** Elasticsearch supports keyword matching and filters such as court, jurisdiction, date, act, or section.
5. **Hybrid evidence selection:** Relevant passages from both retrieval paths are combined and ranked.
6. **Grounded generation or analysis:** The selected evidence is supplied to the relevant application workflow.
7. **Result presentation:** The interface presents an explanation, analytics summary, or precedent-oriented result.
8. **Source traceability:** Source identifiers and supporting passages are intended to help users verify the material behind the result.

## Technology stack

| Technology | Role in the project |
|---|---|
| Python | Backend and application logic |
| FastAPI | Asynchronous REST API layer |
| LangChain | Retrieval and generation orchestration |
| Pinecone | Vector database for semantic retrieval |
| Elasticsearch | Keyword search and metadata filtering |
| Docker | Containerization and consistent deployment |

## Prototype and evaluation

The research paper describes a working application prototype with four connected user-facing workflows: dashboard, natural-language legal research, case analytics, judgment recommendation, and case exploration. It includes screenshots and representative case examples as qualitative implementation evidence.

**Evaluation status matters:** the paper explicitly states that controlled quantitative benchmark results have not yet been included. The reported interface alignment value shown in a prototype screenshot is a display value, not a calibrated probability or validated accuracy metric.

The paper proposes a future evaluation framework that includes:

| Evaluation area | Suggested measures |
|---|---|
| Retrieval quality | Precision@K, Recall@K, MRR, nDCG |
| Evidence grounding | Citation-support rate and human review |
| Precedent recommendation | Top-K precedent recall, ranking quality, explanation relevance, source traceability |
| Operations | Latency, throughput, indexing time, and failure recovery |

## Research paper

The paper is included in the repository as a PDF and is the primary research document:

**[Open the full research paper — Team_21_JusticeVerse_AI_Research_paper_Updated.pdf](Team_21_JusticeVerse_AI_Research_paper_Updated.pdf)**

- **Title:** *JusticeVerse AI: A Hybrid Retrieval-Augmented Framework for Legal Research, Case Analytics, and Precedent Recommendation*
- **Authors:** Srikanth Cherukuvada, Kamalesh Battula, Suryadevara Niteesh, and Pasupuleti Moukshitha.
- **Affiliation:** Department of Computer Science and Engineering, Koneru Lakshmaiah Education Foundation, Bowrampet, Hyderabad, India.
- **Focus:** Hybrid legal retrieval, RAG, legal research assistance, case analytics, and precedent recommendation.
- **Paper scope:** Architecture, prototype description, workflow, evaluation plan, and limitations.

For the paper's main ideas and section-by-section summary, see [docs/RESEARCH_PAPER.md](docs/RESEARCH_PAPER.md).

## Project documents and resources

| Resource | Description |
|---|---|
| [Research paper (PDF)](Team_21_JusticeVerse_AI_Research_paper_Updated.pdf) | Main technical research write-up |
| [Abstract submission](JusticeVerse_Abstract_Submission.docx) | Project motivation, abstract, and high-level scope |
| [Project review presentation](JusticeVerse_Project_Review-1.pptx) | Problem statement, objectives, literature survey, research gap, and proposed approach |
| [Complete project components (Google Drive)](https://drive.google.com/drive/folders/15BnL2wnv0Hl8M8wa94MxQwovpRRq4Gqk?usp=sharing) | Shared project bundle and supporting materials |

The shared Drive folder currently contains the project bundle `JusticeVerse Test (2).zip`. The archive is linked here; it has not been extracted into this repository.

## Team

| Contributor | University ID |
|---|---|
| Kamalesh Battula | 2420030156 |
| Pasupuleti Moukshitha | 2420030164 |
| Suryadevara Niteesh | 2420030178 |

**Project guide:** Dr. Srikanth Cherukuvada  
**Team size:** 3

## Scope, limitations and future work

The research paper describes a prototype and proposed architecture, while also identifying work needed before quantitative or real-world validation.

Potential next steps include:
- Build a representative and well-documented Indian legal evaluation corpus.
- Compare lexical-only, semantic-only, and hybrid retrieval under controlled conditions.
- Add reranking and automated citation verification.
- Evaluate the grounding and completeness of generated responses with human review.
- Test multilingual legal retrieval and jurisdiction-specific performance.
- Add privacy controls, access management, audit logs, and operational monitoring before handling sensitive legal information.

## Responsible use

JusticeVerse AI is an **academic legal research prototype**, not a lawyer, law firm, or legal decision-maker. Its outputs may be incomplete or incorrect and must be checked against authoritative statutes, judgments, and qualified legal advice. A retrieved precedent or similarity score does not establish that a case will have the same outcome.

---

<p align="center">
  <strong>JusticeVerse AI — Researching law through retrieval, context, and evidence.</strong>
</p>
