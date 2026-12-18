# Support Agent Chatbot for CDP

A Flask chatbot prototype for answering how-to questions about Segment, mParticle, Lytics, and Zeotap. It searches a local Whoosh index built from `cdp_docs.json`; when no indexed result is found, it can fall back to OpenAI's Chat Completions API.

**Live demo:** [support-agent-chatbot-for-cdp.onrender.com](https://support-agent-chatbot-for-cdp.onrender.com/)

## Features

- Search platform-specific documentation entries using Whoosh.
- Ask questions through the web UI or the JSON `/ask` endpoint.
- Rebuild the local search index with `/create_index`.
- Use an optional OpenAI API fallback when local search returns no matches.

## Run locally

Requirements: Python and pip.

```bash
git clone https://github.com/Suhassuresha/Support-Agent-Chatbot-for-CDP.git
cd Support-Agent-Chatbot-for-CDP
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the repository root:

```dotenv
OPENAI_API_KEY=your_api_key
```

The key is only needed for the fallback response; indexed answers can be returned without it. Keep your real key private and do not commit `.env`.

Start the development server:

```bash
python app.py
```

Open `http://127.0.0.1:5000`. The app creates the Whoosh index from `cdp_docs.json` when it starts and no index exists.

## API

### Ask a question

```bash
curl -X POST http://127.0.0.1:5000/ask \
  -H 'Content-Type: application/json' \
  -d '{"platform":"Segment","question":"How do I set up a source?"}'
```

The response contains an `answer` array. Set `platform` to `Segment`, `mParticle`, `Lytics`, or `Zeotap`.

### Rebuild the index

```bash
curl -X POST http://127.0.0.1:5000/create_index
```

## Project files

- `app.py` — Flask UI and API routes.
- `indexing.py` — Whoosh index creation and search.
- `cdp_docs.json` — documentation Q&A data used for local retrieval.
- `scrape_cdp_docs.py` — documentation collection script.
- `templates/` and `static/` — browser interface.

## Notes

The retrieval index is built from the repository's bundled data; this is not a live search of vendor documentation. The OpenAI fallback receives the question but is not given retrieved documentation context, so verify its responses against current vendor documentation. The Flask development server enables debug mode; use the included WSGI entry point for deployment rather than exposing debug mode publicly.
