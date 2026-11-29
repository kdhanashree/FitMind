# FitMind – Fitness Knowledge Assistant

**FitMind** is a Retrieval-Augmented Generation (RAG) based fitness knowledge assistant that allows users to ask natural-language questions and receive context-aware answers grounded in a collection of fitness knowledge PDFs.

The application combines semantic search, vector embeddings, and Large Language Models (LLMs) to retrieve relevant information and generate meaningful responses based on the available knowledge base.

🌐 **Live Application:** [https://fit-mind-one.vercel.app/](https://fit-mind-one.vercel.app/)

---

## System Architecture

FitMind consists of two major workflows:

1. **Document Ingestion Pipeline:** Processes fitness knowledge PDFs, extracts text, splits it into smaller chunks, generates embeddings, and stores them in a Qdrant vector database.
2. **User Query Processing:** Converts user questions into embeddings, retrieves semantically relevant chunks, prepares context, and passes it to an LLM for answer generation.

![FitMind Technical Architecture](<img width="1346" height="554" alt="fitmind-diag" src="https://github.com/user-attachments/assets/c62499b1-7b78-4615-9df5-8a2539ddda7f" />
)

---

## How It Works

### 1. Document Ingestion Pipeline

The document ingestion pipeline converts unstructured fitness documents into searchable vector representations.

- **Document Loading:** Loads fitness knowledge PDFs and extracts their textual content.
- **Text Splitting:** Splits extracted text into smaller, manageable chunks using LangChain's `RecursiveCharacterTextSplitter`.
- **Embedding Generation:** Converts text chunks into numerical vector representations using Google Generative AI Embeddings.
- **Vector Storage:** Stores the generated embeddings along with their corresponding text payloads in Qdrant Cloud.

**Chunking Configuration:**
- Chunk Size: 500 characters
- Chunk Overlap: 50 characters

### 2. User Query Processing

When a user submits a question, the following steps take place:

- **Query Embedding:** Converts the user's question into a vector using the same embedding model used during document ingestion.
- **Similarity Search:** Performs semantic similarity search against the stored document embeddings in Qdrant.
- **Chunk Retrieval:** Retrieves the top 5 relevant text chunks based on similarity scores.
- **Context Preparation:** Extracts the text from retrieved chunks and combines them into a single context string.
- **Prompt Construction:** Passes the retrieved context along with the user's question to the LLM.
- **Answer Generation:** Google Gemini generates a response based on the provided context.

---

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js, TypeScript |
| Backend | Python, Django |
| RAG Framework | LangChain |
| Embedding Model | Google Generative AI Embeddings |
| Large Language Model | Google Gemini |
| Vector Database | Qdrant Cloud |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |

---

## Key Features

- Natural-language fitness question answering.
- Semantic search over fitness knowledge documents.
- Context-grounded response generation using an LLM.
- Vector-based document retrieval using Qdrant.
- Separation of document ingestion and query-processing workflows.

---

## API Reference

### Ask a Question

**Endpoint:** `POST /api/ask/`

Accepts a user's fitness-related question and returns an answer generated using the RAG pipeline.

**Request Body:**

```json
{
  "question": "What are the best exercises for upper body strength?"
}
```

**Processing:**

1. Receives the user's question.
2. Generates its embedding.
3. Retrieves relevant chunks from Qdrant.
4. Constructs context using the retrieved information.
5. Passes the context and question to Google Gemini.
6. Returns the generated answer.

---

## Project Structure

```text
FitMind/
│
├── Backend/
│   ├── config/
│   ├── documents/
│   ├── manage.py
│   └── requirements.txt
│
├── Frontend/
│   ├── app/
│   ├── components/
│   └── package.json
│
└── README.md
```

---

## Future Improvements

- User authentication and personalized interactions.
- Streaming LLM responses for better user experience.
- Optimization of retrieval and response-generation latency.
- Improved document ingestion and knowledge-base management.
- Expansion of the fitness knowledge base.

---

**FitMind – Ask questions. Explore knowledge. Understand fitness.**
