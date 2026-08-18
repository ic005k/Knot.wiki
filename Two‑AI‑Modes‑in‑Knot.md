# Two AI Modes in Knot

Knot provides two independent AI‑powered modes, serving completely different purposes. They are not interchangeable and can be enabled separately.

## AI API (Remote Large Language Model)

The remote AI API is used for general‑purpose data analysis and text generation tasks inside the application.

- **Responsible for**: intelligent text analysis, content summarization, reasoning, conversation and other generative‑AI features.
- **Requirement**: You need to provide your own API access configuration, including API endpoint, API key, model name and other parameters.
- **Configuration reference**: Please refer to the documentation provided by your AI service provider for correct parameter values.
- **Network requirement**: Requires internet connection.
- **Independence**: This feature will not work if the "Enable AI" toggle switch is turned off in preferences.
- **Note**: This remote API does **not** handle semantic search for your notes.

## Local Model (Embedding Model)

The local embedding model is dedicated to note semantic search capability only.

- **Responsible for**: generating vector embeddings for local notes, enabling semantic‑based note search. It understands the meaning of text content instead of simple keyword matching.
- **Requirement**: A compatible local embedding model file must be configured in local‑model settings. No API key is needed.
- **Network requirement**: Fully offline, no internet access required after model file is ready.
- **Visible condition**: The bottom‑toolbar semantic search button becomes available only after the local embedding model is properly loaded.
- **Note**: This local embedding model **cannot perform chat, summarization or general LLM reasoning tasks**. It is only for vector‑based searching.

## Quick Comparison

| Item | AI API (Remote LLM) | Local Embedding Model |
|---|---|---|
| Main function | Text generation, analysis, reasoning | Semantic note search |
| Network | Requires internet | Fully offline |
| Credentials | Need API key & endpoint | No credentials needed |
| Dependency | Controlled by "Enable AI" toggle | Loaded from local model file |
| Can do semantic search | ❌ | ✅ |
| Can do chat / summarize | ✅ | ❌ |