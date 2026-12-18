## Charles (Quan) Tran

AI Engineer in Brisbane. I build LLM systems (RAG, agents, document AI) and measure them on held-out data before they ship.

**Open to full-time AI Engineer roles across Australia**, on-site, hybrid or remote, with full working rights.
[LinkedIn](https://www.linkedin.com/in/charlestrann) · charlesquantran@gmail.com

### Selected work

| Project | What it does | Measured result |
|---|---|---|
| [finrag](https://github.com/Yv4cs/Financial-RAG) | Answers questions over 10-K and 10-Q reports, citing the page | 74% correct on 100 held-out FinanceBench questions · retrieval recall@10 0.58 → 0.81 over baseline · 33/33 prompt-injection attacks resisted · $0.0013 per question |
| [DocExtraction](https://github.com/Yv4cs/DocExtraction) | Invoices, insurance estimates and purchase orders to validated data ([live demo](https://docextract-demo.onrender.com)) | 95.2% of 63 held-out documents fully correct · $0.04 and 7.5 s per document |
| [scamcheck](https://github.com/Yv4cs/Security-scam-check-agent) | Scam check for SMS and email, in English and Vietnamese ([demo](https://scam-check-gwff.onrender.com)) | On 1,306 held-out messages: misses 1.3% of scams, marks 0.1% of genuine messages as scams · only 19% reach the LLM; the rest are cleared by a distilled XLM-RoBERTa classifier (ONNX int8, about 17 ms on CPU) |
| [LLM inference lab](https://github.com/Yv4cs/optimisation_labs) | Serving benchmarks on H100 and T4 with vLLM, SGLang and TensorRT-LLM | Batching and FP8 cut cost per output token 113× for Qwen3-8B |
| [context-checkpoint](https://github.com/Yv4cs/context-checkpoint) | Claude Code plugin for long sessions | Checkpoints work at a safe point and audits unused skills and MCP servers |

<sub>The demos run on free hosting, so the first visit after a quiet spell takes about a minute to wake up.</sub>

### How I work

- Design choices are made on a dev set; the held-out test set runs once, at the end.
- Cost and latency per request are reported next to accuracy.
- Prompt injection and data leaks are tested with planted cases, not assumed away.
- Anything the model is unsure about goes to a person.

### Experience

- **Renaissance Labs**, Junior AI Engineer, Jan – Jun 2026. Principal developer of Havest.ai, an LLM-assisted SMS ordering platform that lets one manager at a Brisbane food distributor handle orders from 140+ restaurants (Cloudflare Workers, Gemini, Twilio). Also built an offline LLM system (Ollama, FastAPI, Qdrant) and researched a ROS 2 autonomy stack for NVIDIA Jetson.
- **Prometheus Digitals**, sole trader, Jul 2026 – present. Websites for local businesses.
- **Sprint**, Software Engineer Intern, Sep – Nov 2025. End-to-end Playwright tests for a production commerce platform.
- **Torrens University Australia**, Bachelor of Information Technology, 2023 – 2025.

### Stack

Python · TypeScript · Claude and Gemini APIs · RAG (embeddings, hybrid search, reranking) · FastAPI · Pydantic · PostgreSQL + pgvector · Qdrant · PyTorch · Transformers · ONNX · vLLM · Docker · GitHub Actions · Cloudflare Workers · AWS
