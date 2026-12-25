# Exploring Open and Closed LLMs, Core LLM Terms & Ollama Qwen Desktop

Study and setup notes from my Cohort B14 GenAI learning track covering open- vs. closed-weight Large Language Models, core LLM terminology, and running a local Qwen model via the Ollama desktop app.

## What This Covers

* **Open vs. Closed LLMs**
  * Comparing open-weights models (inspectable weights, self-hosting, local privacy, custom fine-tuning) against closed/API models (managed infrastructure, frontier reasoning, usage-based billing)
  * Trade-offs around latency, cost per token, data residency, and operational overhead
* **Core LLM Terminology**
  * Tokens, context windows, prompts, and system instructions
  * Sampling controls such as `temperature`, top-p, and seeds (and why outputs still vary across runs)
  * Embeddings, vector stores, retrieval (RAG), guardrails, and evaluation metrics
* **Local Setup with Ollama & Qwen**
  * Installing the Ollama desktop app on Windows
  * Pulling and running a Qwen instruct model locally for offline experimentation and prompt testing

## Local Quickstart (Ollama + Qwen)

1. Install the **Ollama** desktop app and confirm the local daemon/service is running.
2. Pull a Qwen model from your terminal (for example, a lightweight instruct variant):
   ```powershell
   ollama pull qwen2.5:0.5b
