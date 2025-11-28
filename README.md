# AI Helpdesk – Local Model Demo (No Paid Subscription)

This version talks to a **local LLM** via **LM Studio** or **Ollama**. Keep your data and costs local.

## Prereqs (Windows 10/11)

- Node.js LTS (v20+)
- One local model runtime (choose ONE):
  - **LM Studio (recommended for beginners)**: Download → open → download a small instruct model (e.g., *Phi-3.5 mini instruct* Q4) → start the **Local Server** (copy the Base URL, e.g., `http://localhost:1234/v1`).
  - **Ollama**: Install → `ollama serve` (if needed) → `ollama pull llama3.2:3b-instruct` → `ollama run llama3.2:3b-instruct` to test.

## Setup

```bash
npm install
copy .env.example .env   # or create .env manually
```

Edit `.env`:

- For **LM Studio**:
```
PROVIDER=lmstudio
LOCAL_BASE_URL=http://localhost:1234/v1
LOCAL_MODEL=Phi-3.5-mini-instruct-q4
```

- For **Ollama**:
```
PROVIDER=ollama
OLLAMA_URL=http://localhost:11434
OLLAMA_MODEL=llama3.2:3b-instruct
```

## Run

```bash
npm run dev
# open http://localhost:3000
```

**Tips**
- Smaller “instruct” models feel more helpful for Q&A.
- If responses look generic, reduce `temperature` in `server.js`.
- If you get connection errors, confirm the model server is running and the URL/port matches your `.env`.
