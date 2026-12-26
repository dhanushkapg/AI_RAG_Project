# PDF Q&A with LlamaIndex and OpenAI

A notebook that loads a PDF, builds a vector index and answers plain-English questions about it. The example document is a CV.

## What it covers

- Loading PDFs with `SimpleDirectoryReader`
- Building a `VectorStoreIndex`
- Asking questions through the default query engine
- Checking the source nodes and similarity scores behind an answer
- Building a custom retriever with `VectorIndexRetriever` and `similarity_top_k=3`

## Setup

```bash
pip install -r requirments.txt
```

Add `OPENAI_API_KEY` to a `.env` file, put your PDFs in a `Data/` folder, then run `python - Copy.ipynb`.

## Files

| File | Purpose |
|---|---|
| `python - Copy.ipynb` | Main notebook |
| `AI_RAG_LlamaIndex_OpenAI_Project.pdf` | Project write-up |
| `requirments.txt` | Dependencies |

## What I noticed

Answers were mixed. Some were right, while others were vague or wrong even though the index was working. Looking at the source nodes helps show whether the problem is retrieval or generation. Better chunking and a stricter prompt are the obvious next things to try.
