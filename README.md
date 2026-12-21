# RagPipeline

# Document Q&A Pipeline (Retrieval-Augmented Generation)

Answering questions about loan documents (PDFs) by pulling out the relevant text and summarizing it.
Example questions: *"What are the penalties for late payments?"*, *"What is the total estimated monthly payment?"*

## How it works
1. **Extract text** from a PDF page by page using PyMuPDF
2. **Index** the text with LlamaIndex and Hugging Face embeddings
3. **Retrieve** the most relevant passages for a question
4. **Answer** using Google Gemini, grounded in the retrieved text

## Retrieval methods I compared
- Vector (semantic) search
- BM25 keyword search
- Hybrid search (vector + BM25)
- Query expansion (QueryFusionRetriever)
- Cross-encoder reranking

I also compared three embedding models on the same questions:
`all-MiniLM-L6-v2`, `intfloat/e5-small-v2`, and `BAAI/bge-small-en-v1.5`.

## Tools
Python, PyMuPDF, LlamaIndex, Hugging Face, Google Gemini, Google Colab

## Run it
Open `pipeline.ipynb` in Colab (badge at the top), add your own Gemini API key with Colab Secrets, and upload a PDF.
