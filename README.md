<h1 align="center">Yaswanth Inaganti</h1>
<h3 align="center">AI Engineer | LLM Agents, RAG and Production ML Systems</h3>
<p align="center">Hyderabad, India</p>
<p align="center">
  <a href="https://linkedin.com/in/yaswanth-inaganti" target="_blank" rel="noreferrer"><img src="https://img.shields.io/badge/LinkedIn-yaswanth--inaganti-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:yaswanthinaganti9@gmail.com"><img src="https://img.shields.io/badge/Email-yaswanthinaganti9%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <!-- Add a Portfolio badge here once the site is live -->
</p>
<p align="center">
  I build AI systems designed for real-world constraints: agentic LLM workflows with safety checks and provider fallbacks,
  retrieval pipelines grounded in trusted data, and ML services with evaluation gates that keep weak models out of production.
  Currently an AI Engineer at Speshway Solutions.
</p>
<hr />
<h3 align="left">What I work on</h3>
<p align="left"><b>AI Engineering</b></p>
<ul>
  <li><b>Agent orchestration:</b> stateful graph workflows with typed state, conditional routing, interrupt and resume for human approval, bounded clarification loops and a defined fallback path for every failure.</li>
  <li><b>Structured outputs and tool calling:</b> schema-validated extraction, typed tool contracts and deterministic parsing so LLM output is safe to act on.</li>
  <li><b>Retrieval systems:</b> chunking strategy, embedding model selection under memory limits, exact vs approximate index trade-offs and prompts grounded in retrieved context to stop hallucinated entities.</li>
  <li><b>LLM evaluation:</b> golden datasets, per-field and per-segment scoring, regression gates in CI and comparisons against simple baselines before anything ships.</li>
  <li><b>Model routing and resilience:</b> multi-provider fallback (hosted, then local, then rule-based), timeouts, retries and graceful degradation when a provider fails.</li>
  <li><b>LLM observability:</b> tracing prompts, latency, token usage and failures to debug behavior in production, not just in notebooks.</li>
  <li><b>ML lifecycle:</b> leakage-safe splits, baseline-gated model promotion, drift monitoring, experiment tracking and reproducible data and model versioning.</li>
</ul>
<p align="left"><b>System Design</b></p>
<ul>
  <li><b>Conversational API design:</b> stateless vs server-side session trade-offs, context window budgeting and payload design for multi-turn systems.</li>
  <li><b>Async and background processing:</b> job queues and workers to move slow inference, notifications and scheduled work off the request path.</li>
  <li><b>Event-driven pipelines:</b> streaming consumers for real-time scoring, with latency tracking and idempotent processing.</li>
  <li><b>Data architecture:</b> batch orchestration, SQL transformation layers and choosing OLTP vs OLAP stores for the workload.</li>
  <li><b>Service boundaries:</b> microservice contracts, health and readiness probes, versioned schema migrations and secrets kept out of code.</li>
  <li><b>Resource-aware deployment:</b> right-sizing models and runtimes for memory and cost limits, containerized services and Kubernetes manifests.</li>
</ul>
<hr />
<h3 align="left">Tech Stack</h3>
<p align="left"><b>Models / LLMs</b><br />
  <img src="https://img.shields.io/badge/Llama_3.3-0467DF?style=flat&logo=meta&logoColor=white" alt="Llama" />
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/Claude-D97757?style=flat&logo=anthropic&logoColor=white" alt="Claude" />
  <img src="https://img.shields.io/badge/Groq-F55036?style=flat" alt="Groq" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/XGBoost-337AB7?style=flat" alt="XGBoost" />
</p>
<p align="left"><b>Orchestration / Frameworks</b><br />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat&logo=onnx&logoColor=white" alt="ONNX" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white" alt="pandas" />
</p>
<p align="left"><b>Retrieval / Storage</b><br />
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat&logo=meta&logoColor=white" alt="FAISS" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/ClickHouse-FFCC01?style=flat&logo=clickhouse&logoColor=black" alt="ClickHouse" />
  <img src="https://img.shields.io/badge/MinIO-C72E49?style=flat&logo=minio&logoColor=white" alt="MinIO" />
</p>
<p align="left"><b>MLOps / Evals / Data</b><br />
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white" alt="MLflow" />
  <img src="https://img.shields.io/badge/BentoML-000000?style=flat" alt="BentoML" />
  <img src="https://img.shields.io/badge/DVC-13ADC7?style=flat&logo=dvc&logoColor=white" alt="DVC" />
  <img src="https://img.shields.io/badge/Evidently-ED0400?style=flat" alt="Evidently" />
  <img src="https://img.shields.io/badge/Langfuse-0A0A0A?style=flat" alt="Langfuse" />
  <img src="https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white" alt="Airflow" />
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat&logo=apachekafka&logoColor=white" alt="Kafka" />
  <img src="https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white" alt="dbt" />
</p>
<p align="left"><b>Backend / Infra</b><br />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white" alt="Pydantic" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git" />
</p>
<p align="left"><b>Frontend</b><br />
  <img src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white" alt="Vite" />
</p>
<hr />
<h3 align="left">Currently</h3>
<ul>
  <li>Building production AI systems as an AI Engineer at Speshway Solutions.</li>
  <li>Building new AI projects and a portfolio site. Featured projects will be added here once they ship.</li>
  <li>Writing the <a href="https://github.com/yaswanthtechie/AI-Engineer-Roadmap-2k26">AI Engineer Roadmap 2026</a>.</li>
</ul>
<hr />
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=yaswanthtechie&show_icons=true&locale=en&layout=compact" alt="yaswanthtechie" />
  <img src="https://github-readme-stats.vercel.app/api?username=yaswanthtechie&show_icons=true&locale=en&hide_rank=true" alt="yaswanthtechie" />
</p>
<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=yaswanthtechie&" alt="yaswanthtechie" />
</p>
<hr />
<p align="center">
  <img src="./assets/glyph-iris-footer.gif" alt="Animated glyph iris" width="100%" />
</p>
<p align="center">
  <sub>Thanks for visiting. Let's build something useful.</sub>
</p>
