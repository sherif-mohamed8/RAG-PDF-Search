# RAG PDF Search

![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

Ask questions about a PDF and get short answers based on its content. This retrieval-augmented generation (RAG) app runs DeepSeek R1 locally through Ollama, so your document is not sent to a cloud language model.

## Screenshots

**Retrieved context**

![Retrieved context](./retreived.png)

**Generated answer**

![Generated answer](./ai%20answer.png)

## Features

- **Local language model:** DeepSeek R1 through Ollama, with no API key
- **Semantic search:** finds passages by meaning with multilingual embeddings and FAISS
- **Visible sources:** shows the four retrieved passages above every answer
- **Multilingual:** the embedding model supports many languages, including Arabic
- **Grounded answers:** the prompt tells the model to say "I don't know" when the document has no answer

## How it works

```mermaid
flowchart LR
    A[PDF] --> B[PDFPlumber<br/>text extraction]
    B --> C[Overlapping chunks]
    C --> D[Multilingual<br/>embeddings]
    D --> E[(FAISS index)]
    Q[Question] --> E
    E -->|Top 4 passages| F[DeepSeek R1<br/>via Ollama]
    Q --> F
    F --> G[Answer]
```

| Component | Choice |
|---|---|
| Interface | Streamlit |
| Text extraction | PDFPlumber |
| Chunking | `RecursiveCharacterTextSplitter`, 20% overlap |
| Embeddings | `paraphrase-multilingual-MiniLM-L12-v2` |
| Vector store | FAISS, in memory |
| Language model | `deepseek-r1` through Ollama |

## Getting started

1. Install [Ollama](https://ollama.com/) and download the model:

   ```bash
   ollama pull deepseek-r1
   ```

2. Clone the repository and install the dependencies:

   ```bash
   git clone https://github.com/sherif-mohamed8/RAG-PDF-Search.git
   cd RAG-PDF-Search
   pip install -r requirements.txt pdfplumber "langchain<1"
   ```

   The app uses import paths from LangChain 0.x, which is why the version is limited.

3. Start the app:

   ```bash
   streamlit run RAG.py
   ```

Then upload a PDF and type your question. The embedding model is downloaded on the first run.

## Limitations

- Scanned PDFs without a text layer are not supported, because the app has no OCR step.
- The document is indexed again after each question, so large files respond slowly.
- Each question is answered on its own, without memory of earlier ones.
- DeepSeek R1 prints its reasoning in `<think>` tags before the answer.

## Project structure

```
├── RAG.py               # Streamlit app and RAG pipeline
├── requirements.txt     # Dependencies
├── retreived.png        # Screenshot of the retrieved context
└── ai answer.png        # Screenshot of the generated answer
```

## Team

- **Sherif Mohamed**: [GitHub](https://github.com/sherif-mohamed8) · [LinkedIn](https://www.linkedin.com/in/sherif-mohamed8)
- **Osama Abo-Bakr**: [GitHub](https://github.com/Osama-Abo-Bakr) · [LinkedIn](https://www.linkedin.com/in/osama-abo-bakr-293614259)
- **Ahmed Noshy**: [GitHub](https://github.com/NASO7Y) · [LinkedIn](https://www.linkedin.com/in/nos7y/)

The project was first published at [NASO7Y/RAG-PDF-Search](https://github.com/NASO7Y/RAG-PDF-Search).

## Contact

**Sherif Mohamed**, AI Engineer

[GitHub](https://github.com/sherif-mohamed8) · [LinkedIn](https://www.linkedin.com/in/sherif-mohamed8) · [Portfolio](https://sherif-mohamed8.vercel.app/) · [sherif.mohamed82004@gmail.com](mailto:sherif.mohamed82004@gmail.com)
