# AskMyPDF: RAG Chatbot

Upload a PDF, ask a question and get an answer based on the document, with the retrieved page numbers.

## How It Works
1. Extract text from the PDF (pypdf)
2. Split it into 500-character chunks with 100 overlap
3. Create embeddings (all-MiniLM-L6-v2)
4. Find the 5 most relevant chunks (FAISS)
5. Generate an answer (Qwen2.5-1.5B-Instruct)

## Tools
Python, pypdf, Sentence Transformers, FAISS, Hugging Face Transformers, Gradio, Google Colab

## How to Run
1. Open the notebook in Google Colab
2. Select **Runtime → Change runtime type → T4 GPU**
3. Run all cells and upload a text-based PDF when asked
4. Open the Gradio link and upload your PDF

## Tested On
A 98-page B.Tech CSE syllabus (478 chunks).

## Limitations
- Scanned PDFs are not supported
- Tables may split badly into chunks
- Retrieval can pick the wrong section
- Answers should be verified against the PDF
