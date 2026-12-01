# gen-ai-basic

A collection of simple Node.js examples demonstrating core Generative AI concepts, LLM SDKs, prompting techniques, and a local RAG (Retrieval-Augmented Generation) pipeline.

## Prerequisites

- [Node.js](https://nodejs.org/) (ES Modules enabled)
- [Docker](https://www.docker.com/) (for running Qdrant in the RAG example)
- API keys for the providers you want to run (`OPENAI_API_KEY`, `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`)

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Configure your API keys:
   - Scripts in `sdk-demo/` read `OPENAI_API_KEY` (via `.env` / `dotenv`), `GEMINI_API_KEY`, or `ANTHROPIC_API_KEY` from environment variables.
   - Scripts in `index.js`, `prompting/`, and `rag/` have an `apiKey` field you can fill in (or replace with `process.env.OPENAI_API_KEY`).

## Project Structure

- **`index.js`** — Basic OpenAI chat completion example.
- **`token.js`** — Token encoding and decoding with `tiktoken`.
- **`sdk-demo/`** — Provider SDK examples:
  - `openai.js` — Structured outputs using Zod (`client.responses.parse`).
  - `openai-stream.js` — Streaming responses.
  - `gemini.js` — Google GenAI SDK (`@google/genai`).
  - `claude.js` — Anthropic SDK (`@anthropic-ai/sdk`).
- **`prompting/`** — Prompt engineering patterns:
  - `zero.js` — Zero-shot prompting.
  - `few-shot.js` — Few-shot prompting with examples.
  - `chain-of-thought.js` — Step-by-step reasoning pipeline (`INITAL` → `THINK` → `ANALYSE` → `OUTPUT`).
  - `cot-tool.js` — Chain-of-thought with tool calling (weather lookup & CLI execution).
- **`rag/`** — PDF Question-Answering using LangChain, OpenAI embeddings, and Qdrant:
  - `docker-compose.yml` — Runs Qdrant locally on port `6333`.
  - `indexing.js` — Loads `system-design.pdf` and stores embeddings in Qdrant.
  - `query.js` — Retrieves relevant PDF chunks and answers queries with page citations.

## Running Examples

Run any script with Node:

```bash
node token.js
node prompting/zero.js
node sdk-demo/gemini.js
```

### Running the RAG Pipeline

From the `rag/` directory:

```bash
cd rag
docker compose up -d
node indexing.js
node query.js
```
