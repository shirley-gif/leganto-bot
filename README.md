# Leganto Bot

This project is a small Flask chatbot that answers Leganto support questions using the Markdown knowledge base in `kb/`.

## How it works

- The app loads all `##` sections from the KB files in `kb/`.
- For each user question, it retrieves the most relevant KB sections with embedding search when a cached embedding index is available, otherwise it falls back to keyword matching.
- It sends the chat history plus the matched KB sections to an LLM.
- The UI shows the answer and the KB sections used for retrieval.

## Run locally

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Set environment variables:

```bash
export OPENAI_API_KEY=your_token_here
export OPENAI_MODEL=gpt-4.1-mini
export OPENAI_API_URL=https://api.openai.com/v1/chat/completions
export OPENAI_EMBEDDING_MODEL=your_embedding_model
export OPENAI_TEMPERATURE=0.2
export OPENAI_VERIFY_SSL=true
```

4. Start the server:

```bash
python app/main.py
```

5. Open:

```text
http://127.0.0.1:8080/ui
```

## API

### `POST /chat`

Request:

```json
{
  "history": [
    {"role": "user", "content": "How do students access Course Reserves?"}
  ]
}
```

Response:

```json
{
  "reply": "…",
  "sources": [
    "Student_Access_and_Use.md / How do I access the reading list for my course?"
  ]
}
```

### `GET /health`

Returns whether the app is up, how many KB sections were loaded, whether the chat model is configured, and whether cached KB embeddings are enabled.

## Notes

- Retrieval uses cached embeddings when available and falls back to lexical matching otherwise.
- The bot is instructed to stay grounded in the KB and avoid inventing DKU policies.
- If `OPENAI_API_KEY` is missing, `/chat` returns the top KB matches instead of calling the model.
- The app does not build KB embeddings during startup by default because that can make boot slow. Build them explicitly and cache them first.

## Build KB embeddings

To precompute and cache section embeddings for the KB:

```bash
python app/build_kb_embeddings.py
```

This writes `.kb_embeddings.json` in the project root. After that, the app will use embedding retrieval on startup without recomputing the section embeddings.

## KB maintenance workflow

When you update any file in `kb/`, rebuild the embedding cache so retrieval stays aligned with the current KB text:

```bash
python3 app/build_kb_embeddings.py
```

Then restart the app if it is already running.

Use this workflow when you:
- edit the contents of an existing KB section
- add a new `##` KB section
- remove a KB section
- rename or reorganize KB files

You do not need to rebuild the cache when only the Flask app code changes and the KB content stays the same.

## DKU gateway

If your school gateway is OpenAI-compatible, point the app at it instead of the default OpenAI endpoint:

```bash
export OPENAI_API_KEY=your_gateway_token
export OPENAI_MODEL=your_gateway_model_name
export OPENAI_API_URL=https://aichat.dukekunshan.edu.cn:3443/v1/chat/completions
export OPENAI_EMBEDDING_MODEL=your_gateway_embedding_model
export OPENAI_TEMPERATURE=1
export OPENAI_VERIFY_SSL=false
python app/main.py
```

Use the actual model name expected by the DKU gateway. The app sends a standard OpenAI-style `chat/completions` request with bearer-token auth.
