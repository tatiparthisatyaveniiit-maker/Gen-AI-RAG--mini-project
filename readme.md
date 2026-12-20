# FinTech Compliance RAG Assistant

A team-built Retrieval-Augmented Generation (RAG) assistant that answers questions
about FinTech compliance processes and payment workflows from a PDF knowledge base.
Built at the **Agnite Hackathon** with LangChain, Google Gemini, FAISS and Streamlit.

![Architecture](./flowchart.png)
<!-- [PENDING: screenshot of the Streamlit UI] -->

## Team Project

This project was developed collaboratively by a team at the Agnite Hackathon.

| Member | Profile |
|---|---|
| [Teammate name] | [GitHub/LinkedIn link] |
| [Teammate name] | [GitHub/LinkedIn link] |
| Satyaveni Tatiparthi | [LinkedIn](https://www.linkedin.com/in/satyaveni-t-206198305/) |

### My Contribution

My role was collaborative, alongside the development team:

- **Research and analysis:** researched how a FinTech compliance RAG system could
  be designed and evaluated suitable implementation approaches.
- **Testing and validation:** tested the application, reviewed its responses, and
  identified areas that needed improvement.
- **Prompt engineering:** worked on refining the system prompt (`prompts.py`) to make
  responses more relevant and useful. [PENDING: specific changes you made]
- **Documentation:** contributed to documenting the project's functionality and
  implementation.
- **Improvements:** took part in identifying issues, discussing fixes, and refining
  the overall solution.

The RAG pipeline and application were built by the team; I did not develop them
independently.

## How It Works

1. **Ingest:** the PDF is loaded with PyPDFLoader, split into chunks (900 characters,
   150 overlap), embedded with `gemini-embedding-001`, and saved as a local FAISS
   index in `vectorstore/`.
2. **Retrieve:** the user's question is matched against the index and the top 5
   chunks are returned. Each chunk is passed to the model labelled with its page
   number.
3. **Generate:** `gemini-2.5-flash` answers using only the retrieved context,
   following the system prompt.

**Prompt design (`prompts.py`):** answers must come only from the retrieved context;
if the answer is absent, the assistant replies that the information is not available
in the provided documentation; it does not give financial advice or explain how to
bypass compliance; responses are limited to 300–400 words in a fixed structure
(overview, step-by-step process, key compliance or technical checks, short summary).

**Input guardrail (`guardrails.py`):** a keyword check flags queries containing any of
ten phrases, such as "bypass", "fake kyc" or "launder money".

**API key rotation:** the engine reads up to three Gemini keys from environment
variables and switches to the next key when a quota error (`ResourceExhausted`)
occurs.

**Streamlit app (`app.py`):** on startup the app builds the FAISS index from the PDF
if no index exists, and otherwise loads the saved one. A query flagged by the
guardrail is rejected with a policy message before any retrieval or generation.
Otherwise the answer is displayed together with the page numbers of the sources used.

## Tech Stack

Python, Streamlit, LangChain, Google Gemini (`gemini-2.5-flash`, `gemini-embedding-001`),
FAISS, PyPDFLoader.

## Setup

```bash
git clone https://github.com/tatiparthisatyaveniiit-maker/Gen-AI-RAG--mini-project.git
cd Gen-AI-RAG--mini-project
pip install -r requirements.txt
```

Create a `.env` file in the project root (never commit it):

```
GOOGLE_API_KEY_1=your_key_here
GOOGLE_API_KEY_2=optional_second_key
GOOGLE_API_KEY_3=optional_third_key
```

Create the `data/` folder (it is git-ignored, so it does not exist after cloning):

```bash
mkdir -p data
```

Then place your knowledge base at `data/fintech_master.pdf`. This file is not included in
the repository. [PENDING: what the hackathon PDF was, and whether a public sample can
be linked]

```bash
streamlit run app.py
```

## Testing

[PENDING: filled only from your actual test notes]

| Test question | Expected | Observed | Outcome / change made |
|---|---|---|---|
| [your real query] | [..] | [..] | [..] |

## Known Limitations

- The knowledge base is a single hard-coded PDF path (`data/fintech_master.pdf`).
- The guardrail is a keyword match on 10 phrases. It can block legitimate compliance
  questions that contain a word like "bypass" or "exploit", and it will miss
  rephrased harmful requests.
- Key rotation only moves forward. Once a key is exhausted it is not retried until the
  app restarts, and when all keys are exhausted requests fail.
- Chunks are embedded one request at a time, so indexing a large PDF is slow and uses
  a lot of quota.
- Retrieval is a fixed top-5 similarity search with no re-ranking or relevance
  threshold. The "not available in the documentation" reply depends on the model
  following the prompt.
- The FAISS index is loaded with `allow_dangerous_deserialization=True`. Only load
  indexes you created yourself.
- No automated tests are included in the repository.

## License

[PENDING: team decision]
