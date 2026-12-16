# RAG Chatbot

A Retrieval-Augmented Generation (RAG) chatbot built with **Streamlit, LangChain, and LangGraph**. The application lets users upload PDF documents and ask questions about their contents, while also providing a small set of tools for general-purpose queries.

The backend uses **Google Gemini** for language generation and embeddings, **FAISS** for similarity-based document retrieval, and **SQLite** to checkpoint conversations.

## Features

- **Chat with PDF documents:** Upload a PDF in the sidebar and ask questions about its contents.
- **RAG pipeline:** Extracts PDF text, splits it into overlapping chunks, embeds the chunks, and retrieves relevant content for a question.
- **Google Gemini integration:** Uses Gemini for assistant responses and Google Generative AI embeddings for document indexing.
- **Tool calling with LangGraph:** The assistant can invoke the available tools when appropriate.
- **Web search:** Uses DuckDuckGo search for general web queries.
- **Calculator:** Supports addition, subtraction, multiplication, and division.
- **Conversation history:** Start a new chat and revisit previous conversation threads from the sidebar.
- **Streaming responses:** Assistant text is streamed in the Streamlit chat interface, with a status indicator when tools are being used.
- **SQLite checkpoints:** LangGraph stores conversation state in `chatbot.db`.

## Tech Stack

| Component | Technology |
|---|---|
| User interface | Streamlit |
| LLM orchestration | LangChain, LangGraph |
| Language model | Google Gemini (`gemini-3.6-flash`, as configured in the backend) |
| Embeddings | Google Generative AI (`gemini-embedding-001`) |
| PDF loading | LangChain `PyPDFLoader` |
| Text splitting | `RecursiveCharacterTextSplitter` |
| Vector store | FAISS |
| Conversation checkpointing | SQLite with LangGraph `SqliteSaver` |
| Web search | DuckDuckGo Search |

## How It Works

1. **Upload a PDF:** Select a PDF from the Streamlit sidebar. The uploaded file is associated with the current chat thread.
2. **Extract text:** `PyPDFLoader` reads the PDF and loads its page content.
3. **Split into chunks:** `RecursiveCharacterTextSplitter` divides the text into chunks of **1,000 characters**, with **200 characters of overlap**.
4. **Create embeddings:** Google Generative AI creates an embedding for each chunk.
5. **Build the vector store:** The document chunks and embeddings are stored in a FAISS vector store. The retriever is configured to return the **two most similar chunks** for a query.
6. **Ask a question:** The user submits a message in the chat interface. LangGraph manages the assistant and tool execution flow.
7. **Retrieve and answer:** When the question concerns the uploaded PDF, the assistant can call the RAG tool, retrieve relevant chunks, and use that context to formulate a response.
8. **Save the conversation:** LangGraph checkpoints conversation state in the SQLite database using the chat's thread ID.

## Available Tools

| Tool | Purpose | Status |
|---|---|---|
| `rag_tool` | Retrieves relevant passages from the PDF indexed for the current chat thread. | Implemented |
| `DuckDuckGoSearchRun` | Searches the web for general queries. | Implemented |
| `calculator` | Performs addition (`add`), subtraction (`sub`), multiplication (`mul`), and division (`div`). | Implemented |
| `get_stock_price` | Intended to retrieve a stock quote through Alpha Vantage. | Placeholder; live fetching is not configured |

> **Note:** The stock-price function is not ready for use. Its request URL is currently empty in the source code, so it does not retrieve live stock data. An appropriately configured API integration is required before enabling this feature.

## Project Structure

```text
RAG-chatbot/
│
├── langgraph_rag_backend.py   # Gemini setup, PDF ingestion, tools, LangGraph workflow
├── streamlit_rag_frontend.py  # Streamlit interface, file upload, chat and thread history
├── chatbot.db                 # SQLite database used for conversation checkpoints
├── .env                       # Create locally to store the Google API key
└── README.md
```

`chatbot.db` is used by the backend and may be created when the application starts. Do not commit personal or sensitive conversation data to a public repository.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/SyedFaiz2001/RAG-chatbot.git
cd RAG-chatbot
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

The repository currently contains the Python source files but does not include a `requirements.txt`. Install the packages used by the application with:

```bash
pip install streamlit langgraph langgraph-checkpoint-sqlite langchain-core langchain-community langchain-text-splitters langchain-google-genai faiss-cpu pypdf python-dotenv duckduckgo-search requests
```

### 4. Configure your Google API key

The backend loads environment variables using `python-dotenv`. Create a file named `.env` in the project root and add your Google AI API key:

```env
GOOGLE_API_KEY=your_google_api_key_here
```

Keep your real API key private. Do not commit `.env` to GitHub. Add it to `.gitignore`:

```gitignore
.env
venv/
__pycache__/
*.pyc
```

### 5. Run the application

From the project root, run:

```bash
streamlit run streamlit_rag_frontend.py
```

Streamlit will print a local URL in the terminal. Open that address in your browser to use the chatbot.

## Using the Chatbot

1. Launch the Streamlit application.
2. In the sidebar, upload a PDF for the current chat.
3. Wait until the PDF indexing status indicates completion.
4. Enter a question in the chat input, such as:
   - `Summarize this document.`
   - `What are the main points discussed in the PDF?`
   - `Explain the section about [topic].`
5. Start a new conversation with **New Chat**, or select an earlier thread from **Past conversations**.
6. You can also ask general questions that may use the web-search or calculator tools.

## Important Implementation Notes

- **PDF retrieval is thread-specific:** Each chat thread has its own retriever and document metadata.
- **PDF indexes are in memory:** The FAISS retrievers are held in the backend process memory. The SQLite database checkpoints conversations, but it does not persist the FAISS indexes. After restarting the application, upload the PDF again to restore document-question answering for a thread.
- **Conversation persistence:** Conversation checkpoints are stored in `chatbot.db` and are associated with thread IDs.
- **Retrieval settings:** The current backend uses a chunk size of 1,000, a chunk overlap of 200, and retrieves the top two similar chunks.
- **Model configuration:** The Gemini model and embedding model are configured in `langgraph_rag_backend.py`.
- **Stock-price integration:** The stock-price tool is unfinished and should not be relied on for live market information.

## Future Improvements

- Persist FAISS indexes so uploaded documents remain available after application restarts.
- Add source citations and page references to document-grounded answers.
- Complete and securely configure the stock-price API integration.
- Add a `requirements.txt` with tested, pinned dependency versions.
- Improve error handling for unsupported, empty, or unreadable PDF files.
- Add support for additional document formats.
- Add automated tests for PDF ingestion, retrieval, tool calls, and conversation history.

## Disclaimer

This project is intended for learning and demonstration purposes. Responses generated by the language model and retrieved document content may be incomplete or inaccurate. Verify important information against the original source material.

---

**Repository:** [SyedFaiz2001/RAG-chatbot](https://github.com/SyedFaiz2001/RAG-chatbot)
