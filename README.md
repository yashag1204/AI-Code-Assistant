# Endee Code Assistant

A high-performance technical assistant for the **Endee** vector database, designed to help developers navigate the codebase, understand implementation details, and build production-ready AI applications.

## 🚀 About Endee

[Endee](https://github.com/endee-io/endee) is a high-performance open-source vector database designed to handle up to **1B vectors** on a single node. It delivers significant performance gains through optimized indexing and execution, making it ideal for:

- **RAG (Retrieval-Augmented Generation)**: Enhance LLMs with private, real-time data.
- **Semantic Search**: Find content by meaning rather than just keywords.
- **Agentic AI**: Provide long-term memory for AI agents.
- **Hybrid Search**: Combine vector similarity with traditional keyword matching.

## 🛠️ Tech Stack

This assistant is built with a modern, high-performance stack:

- **Frontend**: React 19, Tailwind CSS 4, Framer Motion, Lucide React.
- **Backend**: Node.js, Express.
- **AI/LLM**: Google Gemini (via `@google/genai`).
- **Vector Database**: Endee (Mocked implementation for demonstration).

## 🏗️ Implementation Details

### RAG Pipeline
The assistant implements a Retrieval-Augmented Generation (RAG) pipeline:
1. **Query**: User asks a technical question.
2. **Retrieval**: The system searches the Endee knowledge base for relevant context.
3. **Augmentation**: The retrieved context is added to the LLM prompt.
4. **Generation**: Gemini generates a precise, grounded response.

### Technical Dashboard
The UI features a "Mission Control" style dashboard:
- **Active Indexes**: Monitor vector dimensions, metrics, and status.
- **System Metrics**: Real-time tracking of CPU and Memory usage.
- **Semantic Match**: Preview of the most relevant documents for the current query.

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

- `POST /v1/indexes`: Create a new vector index.
- `POST /v1/indexes/{name}/upsert`: Add vectors with metadata.
- `POST /v1/indexes/{name}/search`: Perform high-speed semantic search.
- `GET /v1/health`: Monitor node health and performance.

## 🤝 Community

- **GitHub**: [endee-io/endee](https://github.com/endee-io/endee)
- **Website**: [endee.io](https://endee.io/)
- **Discord**: Join the community for real-time support.

---
Built with ⚡ by the Endee Team.
