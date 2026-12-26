# Document Q&A Pipeline (Retrieval-Augmented Generation)

Answering questions about loan documents (PDFs) by pulling out the relevant text and summarizing it.
Example questions: *"What are the penalties for late payments?"*, *"What is the total estimated monthly payment?"*

## How it works
1. **Extract text** from a PDF page by page using PyMuPDF
2. **Split and index** the text into small chunks (128 tokens) with LlamaIndex and Hugging Face embeddings
3. **Retrieve** the most relevant passages for a question
4. **Answer** using Google Gemini, grounded in the retrieved text

## Retrieval methods I compared
- Vector (semantic) search
- BM25 keyword search
- Hybrid search (vector + BM25)
- Query expansion (QueryFusionRetriever)
- Cross-encoder reranking
- Three embedding models: `all-MiniLM-L6-v2`, `intfloat/e5-small-v2`, `BAAI/bge-small-en-v1.5` (index rebuilt for each)
- Similarity score thresholds (none vs. 0.75)

## What I found
- **Grounded answers:** it correctly answered *"How much does the borrower pay for lender's title insurance?"* ($650.00), and when the answer wasn't in the document (late payment penalties) it said so instead of making something up.
- **Tables are hard:** the loan amount ($380,000) is in the document, but it sits in a table with no labels next to the numbers. Retrieval ranked that chunk 5th, so the model said the amount wasn't stated. Better PDF table parsing would help.
- **Embedding models:** all three picked the same top chunk for the loan-amount question. Their similarity scores differed (0.52, 0.85, 0.75), but scores aren't comparable across models, so the useful comparison is which chunk each one ranks first.
- **Thresholds:** a 0.75 similarity cutoff filtered out every chunk (the best score was 0.52), so the threshold has to be tuned to the document.

## Tools
Python, PyMuPDF, LlamaIndex, Hugging Face, Google Gemini (google-genai), BM25, Google Colab

## Run it
Open `pipeline.ipynb` in Colab (badge at the top), add your own Gemini API key with Colab Secrets, and upload a PDF.
