# Lecture Notes Q&A Assistant

A retrieval-augmented generation (RAG) assistant that answers questions from a PDF document and cites the source page. If the document does not contain the answer, it says so instead of guessing.

## Problem

Students and researchers often search long documents for specific answers. Searching by keyword is slow, and asking a language model directly risks invented answers. This project answers only from the uploaded document and shows where each answer came from.

## How it works

1. **Read:** `pypdf` extracts the text of each page.
2. **Chunk:** each page is split into overlapping chunks of 1,000 characters (200 characters of overlap), and every chunk keeps its page number.
3. **Embed:** each chunk is converted into a vector with the `all-MiniLM-L6-v2` sentence-transformers model.
4. **Retrieve:** the question is embedded in the same way, and the 4 most similar chunks are selected.
5. **Answer:** the retrieved chunks and the question are sent to a Gemini model (`gemini-3.5-flash`), which is instructed to answer only from those excerpts, cite page numbers, and reply "Not found in the document." when the answer is absent.

## Evaluation

The assistant was tested on the paper "Attention Is All You Need" (Vaswani et al., 2017, 15 pages, 60 chunks) with 8 questions. Answers were checked manually against the paper.

| Test | Result |
|---|---|
| 6 answerable questions | 5 fully correct, 1 partially correct |
| 2 unanswerable questions | 2 of 2 correctly refused |

The partially correct answer concerned why positional encoding is used. The assistant gave accurate reasons for choosing the sinusoidal version but did not state the main reason, that the model has no recurrence or convolution.

## Limitations

- Small test set (8 questions) on a single document, checked by hand.
- Works only with text-based PDFs, not scanned images.
- Formulas extracted from PDFs can appear garbled.
- Answers can be incomplete when the retrieved passages miss part of the explanation.
- Language model calls depend on API availability and free-tier daily limits.
- The notebook uses Kaggle file paths and Kaggle Secrets.

## Setup

This project runs as a Kaggle notebook.

1. Create a Kaggle notebook and upload `lecture_notes_qa_assistant.ipynb`.
2. Turn **Internet** on.
3. Upload your own PDF as a private dataset, and update the `PDF_PATH` variable in the notebook.
4. Create a Gemini API key in Google AI Studio and store it in Kaggle **Secrets** under the name `GEMINI_API_KEY`.
5. Run all cells. The notebook installs its own packages:

```
pip install pypdf sentence-transformers numpy google-genai
```

## Future work

- Test retrieving more passages per question to improve completeness.
- Add a simple web interface.
- Support several documents at once.
- Evaluate on a larger, independent set of questions.
