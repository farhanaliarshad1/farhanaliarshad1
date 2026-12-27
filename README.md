<div align="center">

# Farhan Ali Arshad

**AI Engineer focused on Evaluation | Agent Evaluation | Agentic AI and RAG**

<a href="https://farhanaliarshad1.github.io"><img src="https://img.shields.io/badge/Portfolio-0a0d13?style=for-the-badge&logo=googlechrome&logoColor=3ddc97" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/farhan-ali-arshad/"><img src="https://img.shields.io/badge/LinkedIn-0a0d13?style=for-the-badge&logo=linkedin&logoColor=7cc4ff" alt="LinkedIn"></a>
<a href="mailto:farhanali.arshad217@gmail.com"><img src="https://img.shields.io/badge/Email-0a0d13?style=for-the-badge&logo=gmail&logoColor=ff5c7a" alt="Email"></a>
<a href="https://www.kaggle.com/farhanaliarshad"><img src="https://img.shields.io/badge/Kaggle-0a0d13?style=for-the-badge&logo=kaggle&logoColor=20beff" alt="Kaggle"></a>

</div>

---

## 👋 Hey! I'm Farhan

I've always liked finding the bug before the user does.

I started my career in software QA, writing Cypress and Playwright tests for enterprise web applications, and chasing production bugs down to their root cause. The best part was never the bug itself. It was helping a team ship something that simply works for the people who use it.

Today I bring the same mindset to AI. Agents fail in new ways: they pick the wrong tool, retrieve the wrong document or give a confident answer that is wrong. So I build AI agents and RAG systems, and then I try to break them with test cases, adversarial scenarios and clear metrics, so teams can ship AI their users can rely on.

## 🔬 What I Work On

| Area | How I approach it |
|---|---|
| **Agent evaluation** | Testing tool choice, actions and final answers against defined test cases and adversarial scenarios before each release |
| **RAG evaluation** | RAGAS scoring together with Recall@k and MRR, always measured against a baseline |
| **Tracing and debugging** | Following agent runs step by step with Langfuse and structured logs to find where they go wrong |
| **Regression testing for AI** | Fixed evaluation sets that run again after every prompt, model or retrieval change |
| **Building the systems I test** | Agentic applications with LangGraph and LangChain, RAG pipelines with hybrid search and reranking |
| **Model benchmarking** | Fine-tuned small models measured on held-out data (word error rate, latency, size) against existing baselines |

## 🧪 Featured Projects

| Project | What it does | How it was evaluated |
|---|---|---|
| **[ARGUS](https://github.com/farhanaliarshad1/argus-gateway)** · [demo](https://argus-gateway.vercel.app) | Gateway that blocks unauthorized AI agent actions before they run. Team project at the AI Agent Olympics, Milan AI Week (I built the backend). | **100% recall**, 90% precision on 2,240 test scenarios |
| **[Tiny-Kundenservice DE](https://github.com/farhanaliarshad1/tiny-kundenservice-tts)** · [demo](https://tiny-kundenservice-de.vercel.app/) | 21.4 MB German text-to-speech model for customer service that runs on a laptop CPU. | **2.2% WER** vs. 3.8% for Piper, 39 ms median latency |
| **[German Harmful Content Detection](https://github.com/farhanaliarshad1/german-harmful-content-detection)** | Transformers vs. multi-task BERT vs. LLM prompting on German fake news, hate speech and toxicity. | **91% accuracy**, SHAP to expose shortcut learning |
| **[Image Captioning: CNN to Transformers](https://github.com/farhanaliarshad1/image-captioning-cnn-to-transformers)** | Comparison of CNN-RNN and Transformer captioning models, with a VGG16 + LSTM caption generator in TensorFlow and Keras. | Seminar paper, University of Trier |

## 📄 Research

- **German Harmful Content Detection: Fake News, Hate Speech & Toxicity** (2025) · [paper](https://github.com/farhanaliarshad1/german-harmful-content-detection/blob/main/docs/review_paper.pdf)
- **Image Captioning: Transforming Objects into Words** (2024) · [paper](https://github.com/farhanaliarshad1/image-captioning-cnn-to-transformers/blob/main/paper/Image_Captioning_Transforming_Objects_into_Words.pdf)
- **Fake News Detection: Current Trends and Innovative Methodologies** (2024) · [paper](https://github.com/farhanaliarshad1/fake-news-detection-trends-methodologies/blob/main/paper/Fake_News_Detection_Current_Trends_and_Innovative_Methodologies.pdf)

## 🛠 Tech Stack

| | |
|---|---|
| **Agents & LLMs** | LangGraph · LangChain · MCP · tool calling · OpenAI / Gemini APIs · Ollama |
| **Evaluation** | RAGAS · Langfuse · Recall@k / MRR · WER · SHAP · adversarial test sets |
| **Retrieval** | FAISS · Pinecone · ChromaDB · BM25 · hybrid search · reranking |
| **ML** | PyTorch · Hugging Face · scikit-learn · ONNX |
| **Testing** | Playwright · Cypress · Postman · regression suites in CI/CD |
| **Engineering** | Python · FastAPI · Docker · Git · GitHub Actions |

---

<div align="center">

Found a bug in one of my projects? Open an issue, I'd love to see it. :octocat:

</div>
