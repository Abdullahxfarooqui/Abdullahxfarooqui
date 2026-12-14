# Abdullah Farooqui

**AI Engineer · Shifa International Hospitals · Islamabad**

I design, build and operate production LLM systems in an always-on hospital environment. My work is the engineering around the model: agent orchestration, retrieval architecture, deterministic output contracts, and the observability required to run AI where a wrong answer carries operational consequences.

## Platforms I own at Shifa International Hospitals

I am the technical owner of the group's internal AI platforms. The source is private, so what follows is the engineering scope rather than the implementation.

**Operations intelligence platform.** A decision-support system for a four-site hospital group, built data-first. Operational metrics from the hospital's reporting systems land in a single governed data layer that reconciles against source daily, records late corrections instead of silently overwriting them, and flags its own gaps. On that foundation run automated anomaly detection, daily departmental reports and an agentic natural-language interface, so leaders get grounded answers on the measures they own in minutes rather than waiting for a report. Operations used its outpatient waiting-time analytics to bring waits down.

**Enterprise assistant.** An internal GPT assistant serving hospital staff, run as a platform service with the same orchestration, logging and deployment discipline as the operations system.

**Clinical learning and marketing automation.** Contributing engineer on the learning management system and the marketing agent pipelines.

## Engineering principles

- **Orchestration as an explicit state machine.** Every agent step is a node with defined inputs, outputs and failure paths, so behaviour is inspectable rather than emergent.
- **Deterministic contracts at the model boundary.** Structured, validated outputs replace free-form text wherever a downstream system or a decision depends on the result.
- **Observability as a first-class requirement.** Logging and monitoring on every service, so an incorrect answer can be traced to data, retrieval or orchestration instead of being blamed on the model.

## Selected public work

**[Rag-Data-Analyst](https://github.com/Abdullahxfarooqui/Rag-Data-Analyst): analytics assistant for tabular data**
Built on a deterministic-first rule: pandas computes every statistic, trend and anomaly, and the model only interprets. A smart router bypasses vector search for pure aggregations; semantic queries go through hybrid dense and BM25 retrieval with rank fusion and optional cross-encoder reranking. Around that sit tiered caching, an async task queue with circuit breaking, progressive result delivery, and an observability layer for logs, metrics, traces and token usage.
`Python` `pandas` `FAISS` `BM25` `Streamlit`

**[docsense](https://github.com/Abdullahxfarooqui/docsense): document question answering**
A two-stage, dual-model pipeline: one model analyses the query against the retrieved passages and a second generates the answer, over TF-IDF retrieval with keyword boosting and a persistent store. The repository also keeps the first-generation ChromaDB pipeline, including a strict numeric-extraction mode that returns tables or JSON only, enforces units and reports missing values as null.
`Python` `scikit-learn` `ChromaDB` `Streamlit`

**[AI-Assistant](https://github.com/Abdullahxfarooqui/AI-Assistant): first-generation analytics engine**
The single-package predecessor of Rag-Data-Analyst. Streaming table extraction from large PDF, Excel and CSV files, statistics computed in pandas, FAISS retrieval over structured chunks, a four-mode intent router, and validation of generated answers against the retrieved context.
`Python` `pandas` `FAISS` `Streamlit`

**[Bioscout](https://github.com/Abdullahxfarooqui/Bioscout): species identification pipeline**
Hackathon build for citizen-science observations: image classification through a Hugging Face iNaturalist model with generative enrichment of species detail, served from a Next.js application with authenticated submissions.
`Next.js` `TypeScript` `Hugging Face` `Firebase`

**[travelplannerapp](https://github.com/Abdullahxfarooqui/travelplannerapp): Android trip-planning platform**
Final-year project in Kotlin with role-separated admin, organiser and customer flows, preference-driven itinerary generation, map-based route planning, and offline-first persistence with Firebase synchronisation.
`Kotlin` `Android SDK` `Firebase`

## Stack

Python · FastAPI · LangGraph · Claude API · PostgreSQL · ChromaDB · React · Next.js · TypeScript · Kotlin · Docker

## Contact

[LinkedIn](https://www.linkedin.com/in/muhammad-abdullah-farooqui/) · [Email](mailto:abdullahxfarooquii@gmail.com)
