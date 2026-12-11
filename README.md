# 🎙️ Voice Notes Search

Record voice notes, transcribe them automatically and find them later **by meaning**, not just by exact words.

**Live app:** https://voice-notes-search.streamlit.app

> ℹ️ The user interface is currently in Polish. An English version is planned.

## What it does

1. **Record** a voice note directly in the browser.
2. **Transcribe** it to text with OpenAI Whisper.
3. **Save** the note together with its embedding (a numeric representation of its meaning) in a Qdrant vector database.
4. **Search** your notes semantically, e.g. searching for *"shopping"* also finds a note about *"buying groceries"*.

## Tech stack

| Area | Tools |
|---|---|
| App / UI | Streamlit, streamlit-audiorecorder |
| Speech-to-text | OpenAI Whisper (`whisper-1`) |
| Embeddings | OpenAI `text-embedding-3-large` (3072 dimensions) |
| Vector database | Qdrant (cosine similarity) |
| Language | Python 3.11 |

## How semantic search works

Each note is converted into a vector (embedding). When you search, your query is converted into a vector too, and Qdrant returns the notes whose vectors are closest to it (cosine similarity). The result is a relevance **score** shown next to each note.

## Run locally

```bash
git clone https://github.com/gosia-git13/voice-notes-search.git
cd voice-notes-search
pip install -r requirements.txt
```

Create a `.env` file in the project folder:

```
QDRANT_URL=https://your-cluster.cloud.qdrant.io:6333
QDRANT_API_KEY=your-qdrant-api-key
```

Then start the app:

```bash
streamlit run app.py
```

Your OpenAI API key is entered in the app itself and is not stored.

## Deployment

Deployed on Streamlit Community Cloud. Qdrant credentials are provided through Streamlit secrets; locally the app falls back to the `.env` file.

---

Built as part of the *Data Scientist with AI* course.
