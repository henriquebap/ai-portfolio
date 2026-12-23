# Henrique Baptista · AI Portfolio

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-henriquebap.com-0ea5e9?style=for-the-badge&logo=google-chrome&logoColor=white)](https://henriquebap.com/sobre)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Henrique_Baptista-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/henrique-obaptista/)
[![Email](https://img.shields.io/badge/Email-henrique.obap%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:henrique.obap@gmail.com)

</div>

AI Engineer working across generative AI: agents, RAG, evals and voice AI, plus classic ML and computer vision.

- **Currently** — building HOB Oficina, a multi-tenant management system for auto mechanic shops, grown out of the one a real shop runs on every day. Its agents change real data only after a server-side confirmation. Sole engineer.
- **Previously** — ML / AI Engineer at VOA Health: clinical ASR benchmarking and LLM-as-Judge evaluation.
- **Open to** — AI Engineer roles, remote.

This repository is the public index of that work. Most of it runs in private repositories (client systems and my own products), so each entry says what it is and where to see it. The full case studies, with architecture and trade-offs, live at **[henriquebap.com/sobre](https://henriquebap.com/sobre)**.

- Postgraduate Program in Machine Learning Engineering, FIAP (completed 2026)
- Bachelor in Systems Analysis & Development, FIAP (completed Dec 2024)

---

## Featured work

### HOB Oficina · [product page (PT)](https://henriquebap.com/oficina)
*Own product · sole engineer · grew from the system Wil Mec runs on daily, multi-tenant platform live*

The system an auto mechanic shop runs on every day, now a multi-tenant product for other shops, with an AI layer built as a harness around the models.
- Agents with typed tools, one engine across WhatsApp, Telegram and web; a write runs only after a confirmation keyed on the server, never set by the model, and nothing is retried after a write
- LLM ops: per-run tracing (turns, tool calls, latency, tokens, stop reason) that never stores message content, explicit turn limits, and a golden-set eval
- Jev, a TypeSafe System One model, makes the typed judgments (rank, classify, read a reply) with probabilities; code owns the policy and falls back to rules
- Guardrails in code: output check on customer-facing text, customer text wrapped as data, prices hidden from mechanics even in tool output
- One deploy, many shops: each shop isolated by Postgres RLS, with SQL tests over every table in CI and 2,400+ automated tests

```mermaid
flowchart LR
  A[Mechanic, staff or customer<br/>WhatsApp, Telegram or the app] --> B[Router in code<br/>signed webhook, fixed handlers]
  B --> C[LLM agent<br/>typed tools]
  B --> D[Jev judgment<br/>label + probability]
  C --> E[Policy in code<br/>server-keyed confirmation, output check]
  D --> E
  E --> F[Work order and trace<br/>per-shop data under RLS]
```

`Next.js` `TypeScript` `OpenAI Agents SDK` `Jev (TypeSafe)` `Supabase / Postgres`

### Medical AI: from ASR benchmarks to LLM-as-Judge
*ML / AI Engineer at VOA Health, Feb 2025 to Jul 2026 · private system*

- Benchmarked commercial ASR providers on clinical audio (WER/CER, latency, cost) and added a medication-name error rate; found and fixed the harness bugs that had inflated two providers' error rates
- Tested vocabulary prompts on Whisper large-v3 over 1,229 double-annotated clinical clips with paired tests (McNemar, Wilcoxon); the best prompt cut the medication-name error rate
- LLM-as-Judge evaluators for the generated clinical documents, compared against human labels (Cohen's κ); the online judge on LangSmith is a monitoring signal, since agreement stayed below the target
- Dual-annotator curation pipeline (Argilla to Hugging Face Hub) with automatic consensus, plus streaming ASR experiments on VAD, segmentation and latency

```mermaid
flowchart LR
  A[Consultation audio] --> B[VAD and segmentation<br/>how much context the model gets]
  B --> C[ASR provider<br/>chosen by benchmark]
  C --> D[Clinical document<br/>written by an LLM]
  D --> E[Deterministic checks<br/>medication names first]
  E --> F[LLM-as-Judge<br/>monitoring signal]
  F -. evaluation decides the next configuration .-> B
```

`Python` `PyTorch` `Whisper` `Hugging Face` `Argilla` `LangSmith` `AWS S3` `Docker`

### WordinAI · [wordinai.com](https://wordinai.com)
*Own product · live SaaS, built and operated solo*

Turns hours of sermons, lectures and talks into documents people can search and trust.
- Deep agent on deepagents and LangGraph: planning, virtual filesystem, Postgres thread memory, and a source verifier among its subagents
- Citations assembled in code from tool outputs; tool output treated as untrusted
- Hybrid search (pgvector + full text) with a lexical fallback, and model routing by task
- Long-audio transcription on Groq Whisper with OpenAI failover

```mermaid
flowchart LR
  A[Audio or YouTube link] --> B[Transcription<br/>Groq Whisper, OpenAI failover]
  B --> C[Library and indexing<br/>pgvector + full text]
  C --> D[Deep agent<br/>planning, tools, subagents]
  D --> E[Citations in code<br/>built from tool outputs]
  E --> F[Sourced document]
```

`Next.js` `TypeScript` `deepagents / LangGraph` `Whisper` `Supabase / pgvector` `Stripe`

### Education Risk Prediction · [repo](https://github.com/henriquebap/datathon-educacao-passos-magicos) · [live](https://henriquebap-datathon-educacao-passos-magicos.hf.space)
*FIAP capstone · social impact*

End-to-end ML system for identifying educational delay risk at an NGO: XGBoost, FastAPI, and a Streamlit dashboard with an Evidently AI drift report. When every model hit F1 = 1.0, I traced it to label leakage and removed the leaking features.

### Insurance Computer Vision · [repo](https://github.com/henriquebap/R-CNN-OD-Sprint)
*Porto Seguro challenge · Top-10 finalist*

Photo check for bicycle insurance: a FastAPI app calling an object-detection model hosted on Roboflow, with Detectron2 / Mask R-CNN transfer-learning experiments from COCO weights. Team of four; I built the API.

---

## More projects

| Project | What it is | Link |
|---|---|---|
| agent-harness-lab | Support agent on a hand-written harness (Claude API, no framework): turn limit, an irreversible refund only the harness can release, golden set of 20 conversations, a calibrated Claude Haiku judge and a CI gate on pass rate, cost and latency | [repo](https://github.com/henriquebap/agent-harness-lab) |
| Kanji | Native macOS dictation for Portuguese and English in the same sentence: two recognizers merged word by word, on-device correction with Apple Intelligence | [repo](https://github.com/henriquebap/kanji-local-dictation) |
| Experimental Stock Forecasting | PyTorch + FastAPI system whose monitoring exposed weak generalization | [repo](https://github.com/henriquebap/previsao_acoes) |
| Genetic Syndrome Classification | KNN over 320-dimensional image embeddings, t-SNE, multi-metric evaluation | [repo](https://github.com/henriquebap/Genetic_Syndrome_Classification_w_Embeddings_KNN) |
| Marine Vision Systems | Marine litter detection with GELAN-C (YOLOv9 repo, fine-tuned, team of five) and sharks with YOLOv5s trained from scratch | [YOLOv9](https://github.com/henriquebap/Blue-Clean-YoloV9) · [YOLOv5](https://github.com/henriquebap/YoloV5-Shark-Detection) |
