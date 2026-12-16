<p align="center">
  <a href="https://farhanaliarshad1.github.io"><img src="assets/banner.svg" width="100%" alt="Farhan Ali Arshad, AI Engineer"></a>
</p>

<p align="center">
  <a href="https://farhanaliarshad1.github.io"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://farhanaliarshad1.github.io/#ask"><b>Ask my resume</b> (live agent)</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/farhan-ali-arshad/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:farhanali.arshad217@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://www.kaggle.com/farhanaliarshad">Kaggle</a>
</p>

<br>

<p align="center"><b>I build AI agents and RAG systems, and I measure them before they ship:<br>test sets, clear metrics, baselines and regression checks.</b></p>

### AI Evaluation

How I check that an AI system actually works, with the numbers from my own projects:

| What I evaluate | How | Result |
|---|---|---|
| **Agent guardrails** ([ARGUS](https://github.com/farhanaliarshad1/argus-gateway)) | Randomized attack and normal scenarios against the authorization gateway, scored on recall, precision and accuracy | 2,240 scenarios, 100% recall (no missed attacks), 90% precision |
| **AI agents** (Focus AI internship) | Agent outputs tested against defined test cases in a separate test environment, structured logs, failed runs reviewed before each release | Release only after the test cases pass |
| **RAG retrieval** | Hybrid search with reranking vs. a baseline retriever, scored with RAGAS, Recall@3 and MRR on 50+ queries | +13.6% recall and +17.1% ranking over baseline |
| **Speech output** ([Tiny-Kundenservice DE](https://github.com/farhanaliarshad1/tiny-kundenservice-tts)) | Word error rate with Whisper on held-out sentences and a hard-case set, benchmarked against Piper | 2.2% WER vs. 3.8% for Piper |
| **Classifiers** ([German Harmful Content](https://github.com/farhanaliarshad1/german-harmful-content-detection)) | Transformers vs. LLM prompting on the same German datasets, SHAP to find shortcut learning | 91% accuracy, shortcut features exposed |

My background is software QA and test automation (Playwright, Cypress, CI/CD), so I treat AI evaluation like testing: fixed test sets, a baseline to beat, and checks that run again after every change.

### Projects

| Project | What it does | Result |
|---|---|---|
| **[ARGUS](https://github.com/farhanaliarshad1/argus-gateway)** · [demo](https://argus-gateway.vercel.app) | Gateway that checks an AI agent's intended action and blocks unauthorized ones before they run. Team project at the AI Agent Olympics, Milan AI Week; I built the backend (Redis, SSE, Docker). | 100% recall on 2,240 scenarios, &lt;200 ms alerts |
| **[Tiny-Kundenservice DE](https://github.com/farhanaliarshad1/tiny-kundenservice-tts)** · [demo](https://tiny-kundenservice-de.vercel.app/) | 21.4 MB CPU-only German customer-service TTS, fine-tuned in two stages and benchmarked against Piper. | 39 ms median latency, 107x real time, 2.2% WER |
| **RAG Evaluation & Benchmarking** | Hybrid search (dense vectors, BM25, RRF) with cross-encoder reranking and automated RAGAS evaluation. | 100% Recall@3, 96% MRR on 50+ queries |
| **[MediRAG](https://github.com/farhanaliarshad1/MediRAG)** | Clinical RAG over WHO/NICE guidelines, OpenFDA and MedQA, with guardrails and Pydantic-validated, source-cited output. | Every brief cited and schema-validated |
| **Enterprise Knowledge Brain** | Cited Q&A over PDFs, Markdown and Notion, served as a REST API and an MCP server. | Hybrid search + RRF, MCP server |
| **[German Harmful Content Detection](https://github.com/farhanaliarshad1/german-harmful-content-detection)** | Single-task transformers vs. multi-task BERT vs. LLM prompting on German fake news, hate speech and toxicity. | 91% accuracy |

### Papers

- **German Harmful Content Detection: Fake News, Hate Speech & Toxicity** (2025) · [paper](https://github.com/farhanaliarshad1/german-harmful-content-detection/blob/main/docs/review_paper.pdf)
- **Image Captioning: Transforming Objects into Words** (2024) · [paper](https://github.com/farhanaliarshad1/image-captioning-cnn-to-transformers/blob/main/paper/Image_Captioning_Transforming_Objects_into_Words.pdf)
- **Fake News Detection: Current Trends and Innovative Methodologies** (2024) · [paper](https://github.com/farhanaliarshad1/fake-news-detection-trends-methodologies/blob/main/paper/Fake_News_Detection_Current_Trends_and_Innovative_Methodologies.pdf)

### Experience

| Role | When | Outcome |
|---|---|---|
| AI Engineer Intern · Focus AI, Luxembourg | 2026 | OCR + AI document-routing pipelines in n8n, clients' manual processing time down by over 70%. AI agent outputs tested against defined test cases before release |
| Software Automation Engineer · Xplain Data, Munich | 2024 – 25 | 100+ Playwright regression tests for medical workflows, manual QA effort down 45%, test coverage up 40% |
| Software QA Engineer · Computan (remote) | 2021 – 23 | Cypress framework, test coverage from 40% to 70%. REST and GraphQL API testing |

### Stack

```text
agents       LangGraph · LangChain · tool calling · MCP · OpenAI / Gemini APIs · Ollama
retrieval    LlamaIndex · FAISS · Pinecone · ChromaDB · BM25 · cross-encoder reranking
evaluation   RAGAS · Langfuse · Recall@k / MRR · WER (Whisper) · SHAP · adversarial test sets
testing      Playwright · Cypress · Postman · regression suites in CI/CD
ml           PyTorch · Hugging Face · scikit-learn
engineering  Python · FastAPI · Docker · Git · n8n
```

<sub>M.Sc. Natural Language Processing, University of Trier (2024 – 2027) · B.Sc. Software Engineering, University of Gujrat</sub>
