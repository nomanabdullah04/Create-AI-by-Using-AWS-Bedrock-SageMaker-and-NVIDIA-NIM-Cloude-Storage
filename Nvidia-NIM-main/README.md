# NVIDIA NIM Project Guide

This project is a Python learning workspace for using NVIDIA NIM through NVIDIA's OpenAI-compatible API and NVIDIA LangChain integrations.

It contains:

- A direct OpenAI SDK example for a Llama 3 chat completion.
- A Streamlit PDF question-answering application using NVIDIA embeddings, NVIDIA Llama 3, LangChain, FAISS, and retrieval-augmented generation (RAG).
- Four US Census PDF documents under `us_census/`.

> **Security warning:** `requirements.txt` currently contains a line that looks like an NVIDIA API key. Treat it as exposed and rotate/revoke it immediately. Never store API keys in `requirements.txt`, source code, commits, logs, or screenshots. Use a `.env` file that is ignored by Git or a secret manager.

> **Project status:** This is an educational example. The direct script has an empty API key, and the Streamlit app uses older LangChain import paths. Review the compatibility and caveats section before running.

## Table of Contents

- [Project Overview](#project-overview)
- [Files and Responsibilities](#files-and-responsibilities)
- [Features](#features)
- [Architecture](#architecture)
- [Working Process](#working-process)
- [Terms and Concepts](#terms-and-concepts)
- [Setup](#setup)
- [API Key Configuration](#api-key-configuration)
- [Running the Project](#running-the-project)
- [Model and Request Reference](#model-and-request-reference)
- [Advantages](#advantages)
- [Disadvantages and Limitations](#disadvantages-and-limitations)
- [Compatibility and Current-Code Caveats](#compatibility-and-current-code-caveats)
- [Troubleshooting](#troubleshooting)
- [Resources](#resources)
- [License](#license)

## Project Overview

The project demonstrates two NVIDIA NIM use cases:

1. **Direct chat completion** through `app.py`
   - Uses the OpenAI Python SDK.
   - Sends a chat request to NVIDIA's OpenAI-compatible endpoint.
   - Streams the response to the terminal.

2. **PDF question answering with RAG** through `app1.py`
   - Uses Streamlit for a browser UI.
   - Loads PDF files from `us_census/`.
   - Splits documents into chunks.
   - Creates NVIDIA embeddings.
   - Stores vectors in a local FAISS index.
   - Retrieves relevant PDF chunks for a question.
   - Sends context and question to NVIDIA's Llama 3 model.
   - Displays the answer and source chunks.

The direct script demonstrates the lowest-level chat workflow. The Streamlit app demonstrates a higher-level RAG workflow.

## Files and Responsibilities

| File | Responsibility |
|---|---|
| `app.py` | Direct OpenAI SDK example. Creates an OpenAI client with NVIDIA's base URL, sends a streamed Llama 3 chat request, and prints response chunks. |
| `app1.py` | Streamlit PDF RAG application. Loads PDFs, creates NVIDIA embeddings, builds a FAISS vector store, retrieves context, and answers questions with NVIDIA Llama 3. |
| `requirements.txt` | Declares Python packages. It also currently contains a line that appears to be an exposed NVIDIA API key; this must be removed and the key rotated. |
| `us_census/` | Local PDF source documents used by `app1.py`. |
| `LICENSE` | GNU General Public License v3. |
| `README.md` | Project documentation. |

## Features

### Direct chat completion

- Uses NVIDIA's OpenAI-compatible endpoint.
- Uses `meta/llama3-70b-instruct`.
- Sends a user message.
- Controls `temperature`, `top_p`, and `max_tokens`.
- Enables streaming.
- Prints response chunks as they arrive.

### PDF RAG chat

- Loads PDFs from `us_census/`.
- Splits PDFs into chunks.
- Creates NVIDIA embeddings.
- Builds a local FAISS vector store in Streamlit session state.
- Retrieves relevant chunks.
- Sends context and question to Llama 3.
- Displays the answer.
- Displays retrieved source chunks in an expander.

## Architecture

```text
User
  |
  | question
  v
Streamlit app (app1.py)
  |
  | PDF files under us_census/
  v
PyPDFDirectoryLoader
  |
  v
RecursiveCharacterTextSplitter
  |
  v
NVIDIAEmbeddings
  |
  v
FAISS local in-memory vector store
  |
  | question embedding
  v
Similarity retriever
  |
  v
Relevant PDF chunks + question
  |
  v
ChatNVIDIA / meta/llama3-70b-instruct
  |
  v
Answer + source chunks in Streamlit
```

Direct script flow:

```text
Python app.py
  -> OpenAI Python client
  -> NVIDIA OpenAI-compatible base URL
  -> chat.completions.create
  -> streamed Llama 3 response
  -> print response chunks
```

## Working Process

### 1. API authentication

The project uses NVIDIA API keys.

- `app.py` has an empty `api_key` value.
- `app1.py` loads `.env` with `python-dotenv`.
- `app1.py` reads `NVIDIA_API_KEY`.
- It assigns the value to `os.environ["NVIDIA_API_KEY"]`.
- LangChain NVIDIA integrations read this environment variable.

### 2. Direct chat completion

1. `OpenAI` creates a client.
2. `base_url` is set to `https://integrate.api.nvidia.com/v1`.
3. `api_key` must contain a valid NVIDIA API key.
4. `chat.completions.create` sends:
   - model: `meta/llama3-70b-instruct`
   - role: `user`
   - content: `hello`
   - generation settings
   - `stream=True`
5. The response is an iterator of streamed chunks.
6. Each chunk's `delta.content` is printed without a newline.

### 3. PDF ingestion

1. `PyPDFDirectoryLoader("./us_census")` loads PDFs.
2. `loader.load()` creates LangChain documents.
3. `RecursiveCharacterTextSplitter` divides text into chunks.
4. Current settings:
   - `chunk_size=700`
   - `chunk_overlap=50`
5. The code only splits `docs[:30]`, so it uses the first 30 loaded documents.
6. `FAISS.from_documents` creates a vector store.
7. `NVIDIAEmbeddings` creates vectors for each chunk.
8. The vector store is saved in `st.session_state.vectors`.

### 4. PDF question answering

1. The user enters a question.
2. The app creates a retrieval chain.
3. The FAISS retriever searches for chunks similar to the question.
4. `create_stuff_documents_chain` puts retrieved chunks into one prompt.
5. `ChatPromptTemplate` instructs the model to answer only from context.
6. `ChatNVIDIA` sends the prompt to `meta/llama3-70b-instruct`.
7. The answer is returned in `response["answer"]`.
8. Retrieved documents are returned in `response["context"]`.
9. Streamlit displays the answer and source chunk text.

### 5. Session state behavior

`app1.py` creates the vector store only when `"vectors"` is absent from `st.session_state`.

- The first click of **Documents Embedding** creates vectors.
- Later clicks reuse the existing vector store.
- Refreshing/restarting Streamlit may reset session state.
- The app does not persist the FAISS index to disk.

## Terms and Concepts

| Term | Meaning in this project |
|---|---|
| NVIDIA NIM | NVIDIA Inference Microservices; NVIDIA-hosted model endpoints and inference capabilities. |
| NVIDIA API Catalog / Integrate API | NVIDIA hosted API endpoint used by `app.py` at `https://integrate.api.nvidia.com/v1`. |
| OpenAI-compatible API | API shape similar to OpenAI chat completions, allowing the OpenAI SDK to call NVIDIA's endpoint. |
| OpenAI Python SDK | `openai` package used by `app.py` to create a client and chat completion. |
| `base_url` | API endpoint URL. This project uses NVIDIA's `/v1` endpoint. |
| API key | Secret credential used to authenticate NVIDIA API requests. |
| `NVIDIA_API_KEY` | Environment variable expected by NVIDIA LangChain integrations. |
| `.env` | Local environment file loaded by `python-dotenv`. |
| `python-dotenv` | Package that loads environment variables from `.env`. |
| Secret manager | Secure external service for storing credentials, such as AWS Secrets Manager or Azure Key Vault. |
| Foundation model | Large pre-trained model used for language generation. |
| Meta Llama 3 70B Instruct | Model ID `meta/llama3-70b-instruct` used by both scripts. |
| Chat completion | API operation that receives a list of messages and produces a model response. |
| Message | A chat input with a role and content. This project uses `role="user"`. |
| Role | Sender category in chat, such as `user`, `assistant`, or `system`. |
| System prompt | Instructions given to a model before user messages. This project does not use one. |
| User prompt | User question/instruction sent to the model. |
| `temperature` | Sampling randomness. Lower values are usually more deterministic. |
| `top_p` | Nucleus sampling threshold. |
| `max_tokens` | Maximum output tokens requested. |
| Streaming | Receiving model output incrementally instead of waiting for the complete response. |
| Chunk | A partial streamed response or a section of source document text. |
| `delta.content` | Incremental text content in an OpenAI-compatible streamed chunk. |
| NIM endpoint | Hosted NVIDIA model inference URL. |
| NVIDIA Embeddings | LangChain integration that sends text to NVIDIA embedding models. |
| `NVIDIAEmbeddings()` | Embedding class used by `app1.py`. It uses the configured NVIDIA API key. |
| Embedding | Numerical vector representing the semantic meaning of text. |
| Vector | A list of numbers used for semantic comparison. |
| Vector store | Storage that keeps text chunks and embeddings. |
| FAISS | Facebook AI Similarity Search library used for local vector search. |
| `FAISS.from_documents` | Builds a FAISS index from documents and an embedding model. |
| In-memory vector store | FAISS object kept in Streamlit session state; it is lost when session state resets. |
| Retriever | Component that searches a vector store for relevant chunks. |
| Similarity search | Search method that finds vectors closest to the question vector. |
| `as_retriever()` | Converts a FAISS vector store into a LangChain retriever. |
| RAG | Retrieval-augmented generation: retrieve relevant source chunks, then provide them to an LLM. |
| Context | Retrieved source text supplied to the model. |
| Grounding | Supporting an answer with retrieved source context. |
| Hallucination | A confident response that is unsupported or incorrect. RAG reduces but does not eliminate it. |
| PDF loader | Component that reads PDF files into LangChain documents. |
| `PyPDFDirectoryLoader` | LangChain loader used to load PDFs from `./us_census`. |
| Document | LangChain object containing text and optional metadata. |
| Text splitter | Component that divides documents into smaller chunks. |
| `RecursiveCharacterTextSplitter` | Splitter that recursively tries natural boundaries such as paragraphs or sentences. |
| Chunk size | Target maximum text length for a chunk. The project uses 700 characters. |
| Chunk overlap | Repeated text between neighboring chunks. The project uses 50 characters. |
| `docs[:30]` | Python slice that limits ingestion to the first 30 loaded documents. |
| LangChain | Framework for connecting models, prompts, loaders, splitters, retrievers, and chains. |
| `ChatNVIDIA` | LangChain chat model wrapper for NVIDIA endpoints. |
| `ChatPromptTemplate` | LangChain template for chat instructions and variables. |
| `create_stuff_documents_chain` | LangChain chain that puts retrieved documents into one prompt. |
| `create_retrieval_chain` | LangChain chain that combines a retriever and document-answering chain. |
| `stuff` | Chain strategy that puts all retrieved documents into one prompt. |
| `invoke` | Synchronous LangChain operation that runs a chain. |
| `response["answer"]` | Generated answer returned by the retrieval chain. |
| `response["context"]` | Retrieved documents returned by the retrieval chain. |
| Streamlit | Python web UI framework used by `app1.py`. |
| Session state | Streamlit storage tied to a user session. It holds the FAISS vector store. |
| Expander | Streamlit UI component that shows/hides source chunks. |
| `time.process_time()` | CPU process timer used to measure processing time. |
| Model access | Permission/availability required to invoke a model through NVIDIA NIM. |
| Quota | Usage limit on API requests or tokens. |
| Throttling | Request rejection caused by exceeding throughput limits. |
| On-demand inference | Pay-per-use API inference, depending on NVIDIA pricing and endpoint. |
| Guardrails | Safety/content controls, not implemented by this project. |
| Model availability | Whether a model is accessible in the endpoint/account/region. |
| Inference | Running a model to produce an output. |
| Token | Text unit used by a model for input/output limits and billing. |
| Latency | Time between request and response. Streaming reduces perceived latency. |
| Citation | Source reference supporting an answer. This project shows source chunk text but not page citations. |
| OCR | Optical character recognition for scanned/image-only PDFs. |

## Setup

### Requirements

- Python 3.9+ recommended.
- A valid NVIDIA API key.
- Internet access.
- NVIDIA NIM/model access for `meta/llama3-70b-instruct`.
- Enough local disk for PDFs and Python packages.

### Create a virtual environment

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Windows Command Prompt:

```bat
.venv\Scripts\activate.bat
```

Linux/macOS:

```bash
source .venv/bin/activate
```

### Install packages

The current `requirements.txt` contains an API-key-like line. Remove that line before installing. Then install packages explicitly:

```bash
python -m pip install --upgrade pip
python -m pip install openai langchain-nvidia-ai-endpoints langchain-community langchain langchain-core faiss-cpu python-dotenv streamlit pypdf
```

Older LangChain package combinations may be required for `app1.py` import paths. Review the compatibility caveats.

### Create `.env`

Create a file named `.env` in the project root:

```env
NVIDIA_API_KEY=your_new_api_key
```

Create `.gitignore` if it does not exist and add:

```gitignore
.env
.venv/
__pycache__/
*.py[cod]
```

Never commit `.env`.

## API Key Configuration

### Direct script: `app.py`

`app.py` currently has:

```python
api_key = ""
```

Set it to your key only for local testing, or preferably load it from an environment variable:

```python
import os
api_key = os.environ["NVIDIA_API_KEY"]
```

Do not hardcode a real key.

### Streamlit app: `app1.py`

`app1.py` loads `.env`, reads `NVIDIA_API_KEY`, and assigns it to `os.environ`.

For PowerShell:

```powershell
$env:NVIDIA_API_KEY="your_new_api_key"
```

For Command Prompt:

```bat
set NVIDIA_API_KEY=your_new_api_key
```

For Linux/macOS:

```bash
export NVIDIA_API_KEY="your_new_api_key"
```

For production, use a secret manager or platform-provided secret injection rather than `.env`.

### Exposed key warning

The current `requirements.txt` contains a line that appears to be an NVIDIA API key. It should be considered compromised.

1. Revoke/rotate that key in NVIDIA's account/API key management.
2. Generate a new key.
3. Remove the key-like line from `requirements.txt`.
4. Remove it from Git history if it was committed.
5. Update all environments to use the new key.
6. Review NVIDIA account usage for unexpected activity.

## Running the Project

### Direct chat example

```bash
python app.py
```

Before running:

- Set a valid API key.
- Confirm `meta/llama3-70b-instruct` is available.
- Confirm the NVIDIA endpoint/model access.

The script prints streamed text to the terminal.

### Streamlit PDF RAG app

```bash
streamlit run app1.py
```

1. Open the Streamlit URL shown in the terminal.
2. Confirm `us_census/` contains PDF files.
3. Click **Documents Embedding**.
4. Wait for `Vector Store DB Is Ready`.
5. Enter a question.
6. Read the answer.
7. Open **Document Similarity Search** to inspect retrieved chunks.

The app will error if a question is entered before the vector store is created.

## Model and Request Reference

| Use | Model ID | Notes |
|---|---|---|
| Direct chat | `meta/llama3-70b-instruct` | OpenAI-compatible chat completion. |
| Streamlit chat | `meta/llama3-70b-instruct` | `ChatNVIDIA(model="meta/llama3-70b-instruct")`. |
| Embeddings | Not explicitly selected | `NVIDIAEmbeddings()` uses its default embedding model. |

The direct request uses:

```text
messages: [{"role": "user", "content": "hello"}]
temperature: 0.5
top_p: 1
max_tokens: 1024
stream: true
```

Model IDs, endpoint behavior, embedding defaults, pricing, quotas, and availability can change. Confirm current NVIDIA documentation.

## Advantages

### NVIDIA NIM/NVIDIA API

- Hosted model inference without operating model servers.
- OpenAI-compatible API shape for familiar SDK usage.
- One endpoint for chat completion integration.
- Streaming support improves perceived response speed.
- NVIDIA LangChain integrations simplify embedding/chat setup.
- NVIDIA-hosted models can be accessed without managing GPU infrastructure.

### RAG application

- Answers can be grounded in local PDF context.
- Relevant chunks are retrieved instead of sending every PDF to the model.
- FAISS provides fast local similarity search.
- Streamlit provides a simple browser UI.
- Retrieved source chunks are shown for inspection.
- The same RAG pattern can be adapted to other PDF collections.
- The project demonstrates document loading, splitting, embeddings, retrieval, and generation.

### Direct example

- Small and easy to understand.
- Demonstrates OpenAI SDK compatibility.
- Demonstrates streaming response handling.
- Shows model parameters in a single file.

## Disadvantages and Limitations

### General NVIDIA API/NIM limitations

- Requires internet access and a valid API key.
- API usage may incur charges.
- Model availability and endpoint behavior can change.
- Quotas and throttling may limit requests.
- Hosted model output can be inaccurate or hallucinated.
- API keys and account usage require security monitoring.
- Production workloads require retries, backoff, timeout, and observability.
- Model behavior and pricing can change.

### Project limitations

- `app.py` has an empty API key.
- `app.py` does not load `NVIDIA_API_KEY` from environment variables.
- `app.py` has no error handling.
- `app.py` has no retry/backoff.
- `app.py` has no timeout configuration.
- `app.py` prints raw streamed text but has no reusable function/API.
- `app1.py` uses a hardcoded model ID.
- `app1.py` does not explicitly select an embedding model.
- `app1.py` does not validate that `NVIDIA_API_KEY` exists.
- `app1.py` assigns `os.getenv("NVIDIA_API_KEY")` to `os.environ`; missing values can cause a type error.
- `app1.py` imports unused packages/classes.
- `app1.py` has no error handling.
- `app1.py` has no retry/backoff.
- `app1.py` has no timeout configuration.
- `app1.py` does not validate PDF availability.
- `app1.py` does not validate that a question is non-empty.
- A question entered before embedding will access a missing `st.session_state.vectors`.
- The vector store exists only in Streamlit session state.
- Refresh/restart loses the vector store.
- The app does not persist FAISS to disk.
- The app does not detect changed PDFs.
- The app does not rebuild vectors when source PDFs change.
- `docs[:30]` limits ingestion to the first 30 documents.
- Chunk size/overlap are fixed.
- `k`/retrieval count is not explicitly configured.
- `stuff` puts all retrieved documents into one prompt.
- Retrieved context may exceed model limits.
- PDF extraction quality depends on PDF structure.
- Scanned/image-only PDFs may require OCR.
- Source chunks are shown but page numbers/citations are not preserved.
- The prompt tells the model to answer only from context but cannot guarantee grounding.
- The app has no authentication or authorization.
- The app has no conversation history.
- The app has no guardrails/moderation.
- The app has no logging/monitoring.
- The app has no automated tests.
- `requirements.txt` contains an API-key-like line.
- `requirements.txt` is not a reproducible pinned dependency file.
- `requirements.txt` may try to install the exposed key-like string as a package.
- `.gitignore` does not exist in the project root.
- `.env` may be committed unless `.gitignore` is added.
- The project license is GPL-3.0; downstream use/distribution must follow GPL-3.0 obligations.

## Compatibility and Current-Code Caveats

### API key-like requirement

The current `requirements.txt` contains a line that appears to be a NVIDIA API key.

- It is not a valid normal package requirement.
- It should be removed.
- It should be treated as exposed.
- The key should be revoked and replaced.

### Direct script API key

`app.py` has:

```python
api_key = ""
```

The direct script will not authenticate until a valid key is supplied.

### LangChain import paths

`app1.py` imports older paths such as:

- `langchain.embeddings.OllamaEmbeddings`
- `langchain.text_splitter.RecursiveCharacterTextSplitter`
- `langchain.chains.combine_documents.create_stuff_documents_chain`
- `langchain.chains.create_retrieval_chain`
- `langchain_community.vectorstores.FAISS`

Current LangChain releases may use different package paths or APIs. You may need to:

- pin compatible historical package versions,
- update imports,
- update chain APIs,
- update NVIDIA integration APIs,
- test response shapes.

### NVIDIA embedding default

`NVIDIAEmbeddings()` does not explicitly select an embedding model. Its default can change. For reproducible behavior, explicitly select a currently supported embedding model after confirming NVIDIA documentation.

### Model availability

The model ID `meta/llama3-70b-instruct` is historical/current-code-specific. Confirm:

- the model is still available,
- your account/key has access,
- the endpoint supports the model,
- the request/response schema is unchanged.

### Requirements

`requirements.txt` does not have pinned versions. It also contains the API-key-like line. Use a clean, pinned environment for reproducible builds.

## Troubleshooting

### `AuthenticationError` / unauthorized

- Confirm the key is valid and not revoked.
- Confirm the key is loaded by the application.
- Confirm `app.py` has a valid key.
- Confirm `NVIDIA_API_KEY` is set for `app1.py`.
- Rotate the exposed key from `requirements.txt`.

### `TypeError` from `os.environ[...]`

- `NVIDIA_API_KEY` may be missing.
- Confirm `.env` exists and contains the key.
- Confirm `load_dotenv()` found `.env`.
- Confirm the environment variable is set.

### `ModuleNotFoundError`

- Activate the virtual environment.
- Install packages from the explicit install command.
- Check LangChain package versions.
- Check current import paths.

### `No module named 'dotenv'`

```bash
python -m pip install python-dotenv
```

### `No module named 'faiss'`

```bash
python -m pip install faiss-cpu
```

### `No module named 'pypdf'`

```bash
python -m pip install pypdf
```

### Model not found / unavailable

- Confirm `meta/llama3-70b-instruct` is still supported.
- Confirm API key/account access.
- Confirm NVIDIA endpoint/model availability.
- Check current NVIDIA model catalog.

### Quota / throttling

- Reduce request frequency.
- Add retries with exponential backoff.
- Use current quota limits.
- Request a quota increase if appropriate.

### `st.session_state.vectors` missing

- Click **Documents Embedding** before asking a question.
- Confirm `us_census/` contains PDFs.
- Confirm the vector creation completed.
- Refresh/restart may reset session state.

### PDF loading problems

- Confirm PDFs are under `us_census/`.
- Confirm files are readable PDFs.
- Scanned PDFs may require OCR.
- Check PDF extraction quality.

### Answer is not grounded

- Verify retrieved source chunks.
- Improve prompt instructions.
- Increase retrieval count.
- Adjust chunk size/overlap.
- Use a more suitable embedding model.
- Add citation/page metadata.

### Streamlit app is slow

- Embedding many PDFs takes time.
- Reduce PDF count.
- Reduce `docs[:30]` ingestion.
- Adjust chunk size.
- Cache vector creation.
- Persist FAISS to disk.

## Resources

### Official NVIDIA resources

- [NVIDIA Developer](https://developer.nvidia.com/)
- [NVIDIA NIM](https://www.nvidia.com/en-us/ai/)
- [NVIDIA NIM for Developers](https://build.nvidia.com/)
- [NVIDIA API Catalog](https://build.nvidia.com/)
- [NVIDIA NIM Documentation](https://docs.nvidia.com/nim/)
- [NVIDIA API Key Management](https://build.nvidia.com/)
- [NVIDIA Model Catalog](https://build.nvidia.com/models)
- [NVIDIA AI Enterprise / NIM](https://www.nvidia.com/en-us/data-center/products/ai-enterprise/)
- [NVIDIA OpenAI-Compatible API](https://docs.api.nvidia.com/)

### Official SDK/framework resources

- [OpenAI Python SDK](https://github.com/openai/openai-python)
- [OpenAI Chat Completions API](https://platform.openai.com/docs/api-reference/chat)
- [LangChain Documentation](https://python.langchain.com/docs/get_started/introduction)
- [LangChain NVIDIA AI Endpoints](https://python.langchain.com/docs/integrations/providers/nvidia/)
- [LangChain Community](https://python.langchain.com/docs/integrations/providers/)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [FAISS GitHub](https://github.com/facebookresearch/faiss)
- [PyPDF Documentation](https://pypdf.readthedocs.io/)
- [python-dotenv](https://saurabh-kumar.com/python-dotenv/)

### Model resources

- [Meta Llama on NVIDIA](https://build.nvidia.com/meta/)
- [Meta Llama Models](https://www.llama.com/)
- [NVIDIA Embedding Models](https://build.nvidia.com/models)

### Local project resources

- `app.py`
- `app1.py`
- `requirements.txt`
- `us_census/`
- `LICENSE`

## License

This project is licensed under the GNU General Public License v3.0. See `LICENSE`.
#   C r e a t e - A I - b y - U s i n g - A W S - B e d r o c k - S a g e M a k e r - a n d - N V I D I A - N I M - C l o u d e - S t o r a g e  
 