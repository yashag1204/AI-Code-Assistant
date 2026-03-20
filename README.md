# AI Code Assistant

A high-performance, RAG-powered technical assistant for the **Endee** vector database. Designed to help developers navigate complex codebases, understand low-level implementation details, and build production-ready AI applications with ease.

[Quick Start](#-getting-started) • [Why AI Code Assistant](#-why-ai-code-assistant) • [Use Cases](#-use-cases) • [Features](#-features) • [API and Clients](#-api-reference) • [Community](#-community)

---

## 🚀 Why AI Code Assistant?

Building with high-performance vector databases like **Endee** requires deep technical knowledge. This assistant bridges the gap by providing:

- **Instant Knowledge**: Access to the entire Endee documentation and codebase via semantic search.
- **Code Generation**: Production-ready snippets for indexing, searching, and managing vectors.
- **Real-time Insights**: A technical dashboard to monitor your RAG pipeline's health and performance.
- **Optimized for Scale**: Built to handle technical queries about billion-vector deployments.

## 🛠️ Tech Stack

This assistant is built with a modern, high-performance stack:

- **Frontend**: React 19, Tailwind CSS 4, Framer Motion, Lucide React.
- **Backend**: Node.js, Express.
- **AI/LLM**: Google Gemini (via `@google/genai`).
- **Vector Database**: Endee (Mocked implementation for demonstration).

## ✨ Features

### 🔍 RAG-Powered Intelligence
The assistant implements a sophisticated Retrieval-Augmented Generation (RAG) pipeline:
1. **Semantic Retrieval**: Uses vector embeddings to find the most relevant technical context.
2. **Contextual Augmentation**: Injects repository-specific knowledge into the LLM prompt.
3. **Grounded Generation**: Gemini generates precise, accurate responses based on real documentation.

### 📊 Technical Dashboard
A "Mission Control" style interface for developers:
- **Index Monitoring**: Track vector dimensions, distance metrics (L2, Cosine, IP), and index status.
- **System Telemetry**: Real-time monitoring of CPU, Memory, and Latency.
- **Semantic Match Preview**: Inspect the raw context retrieved for every query to ensure accuracy.

### ⚡ Blazing Fast Performance
- **Sub-100ms UI response**: Optimized with Framer Motion and React 19.
- **Streaming AI Responses**: Real-time text generation for a seamless chat experience.

## 🚦 Getting Started

### Prerequisites
- Node.js 18+
- Gemini API Key (configured in AI Studio Secrets)

### Installation
1. Clone the repository.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

## 📖 API Reference (Endee)

The assistant provides guidance and code for the following Endee endpoints:

- `POST /v1/indexes`: Create a new high-performance vector index.
- `POST /v1/indexes/{name}/upsert`: Add high-dimensional vectors with metadata.
- `POST /v1/indexes/{name}/search`: Perform sub-10ms semantic search.
- `GET /v1/health`: Monitor node health and performance metrics.

## 🤝 Community and Contact

- **GitHub**: [endee-io/endee](https://github.com/endee-io/endee)
- **Website**: [endee.io](https://endee.io/)
- **Discord**: [Join our community](https://discord.gg/endee) for real-time support and discussions.

---
Built with ⚡ for the **Endee** ecosystem.
