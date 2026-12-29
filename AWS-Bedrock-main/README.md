# AWS Bedrock Project Guide

This project is a Python learning workspace for using Amazon Bedrock through the AWS SDK for Python (`boto3`). It contains direct Bedrock examples for text generation and image generation, plus a Streamlit PDF chat application that uses Bedrock embeddings, FAISS, LangChain, and retrieval-augmented generation (RAG).

> **Project status:** This repository is an educational example. Some model IDs and package APIs are older than current AWS/LangChain releases. Review the "Compatibility and current-code caveats" section before running the project.

## Table of Contents

- [Project Overview](#project-overview)
- [Files and Responsibilities](#files-and-responsibilities)
- [Features](#features)
- [Architecture](#architecture)
- [Working Process](#working-process)
- [Terms and Concepts](#terms-and-concepts)
- [Setup](#setup)
- [AWS Configuration](#aws-configuration)
- [Running the Project](#running-the-project)
- [Model and Request Reference](#model-and-request-reference)
- [Advantages](#advantages)
- [Disadvantages and Limitations](#disadvantages-and-limitations)
- [Compatibility and Current-Code Caveats](#compatibility-and-current-code-caveats)
- [Troubleshooting](#troubleshooting)
- [Resources](#resources)
- [License](#license)

## Project Overview

The project demonstrates four Bedrock use cases:

1. **Direct AI21 text generation** through `claude.py`.
2. **Direct Meta Llama 2 text generation** through `llama2.py`.
3. **Direct Stable Diffusion image generation** through `stablediffusion.py`.
4. **PDF question answering** through `app.py`, combining:
   - PDF loading
   - text splitting
   - Amazon Titan embeddings
   - FAISS vector search
   - AI21 or Llama 2 generation
   - Streamlit UI

The direct scripts show the lowest-level Bedrock workflow: create a boto3 Bedrock Runtime client, create a JSON payload, call `invoke_model`, decode the response, and print or save the result.

The Streamlit application shows a higher-level RAG workflow: ingest PDFs, convert text into embeddings, store embeddings in a local FAISS index, retrieve relevant chunks for a question, place those chunks in a prompt, and send the prompt to a foundation model.

## Files and Responsibilities

| File | Responsibility |
|---|---|
| `app.py` | Streamlit PDF chat application. Loads PDFs from `data/`, splits text, creates Titan embeddings, stores/loads FAISS, retrieves relevant context, and generates answers with AI21 or Llama 2. |
| `claude.py` | Direct Bedrock `invoke_model` example for AI21 Jurassic-2 Mid. Despite the filename, the current code uses AI21, not Anthropic Claude. |
| `llama2.py` | Direct Bedrock `invoke_model` example for Meta Llama 2 70B Chat. |
| `stablediffusion.py` | Direct Bedrock `invoke_model` example for Stable Diffusion XL. Decodes the returned base64 image and saves `output/generated-img.png`. |
| `test.json` | Example Llama 2 request body used for testing or request inspection. |
| `requirements.txt` | Current declared packages: `boto3` and `awscli`. It does not declare all packages imported by `app.py`. |
| `.gitignore` | Standard Python ignore patterns. |
| `LICENSE` | GNU General Public License v3. |

## Features

### Direct text generation

- Sends a prompt to Bedrock Runtime.
- Controls generation with `temperature`, `topP`/`top_p`, and maximum token/length values.
- Parses the model-specific JSON response.
- Prints generated text to the terminal.

### Direct image generation

- Sends text prompts and weights to Stable Diffusion XL.
- Controls image guidance, seed, steps, width, and height.
- Decodes the returned base64 image.
- Saves the generated image under `output/generated-img.png`.

### PDF chat with RAG

- Loads all PDFs from a local `data/` directory.
- Splits documents into overlapping chunks.
- Creates vector embeddings with Amazon Titan Embed Text v1.
- Stores vectors in a local FAISS index named `faiss_index`.
- Retrieves the three most similar chunks for a question.
- Sends retrieved context and the question to AI21 or Llama 2.
- Displays the generated answer in Streamlit.

## Architecture

```text
User
  |
  | PDF files in data/
  v
PyPDFDirectoryLoader
  |
  v
RecursiveCharacterTextSplitter
  |
  v
Amazon Titan Embed Text v1 (Bedrock Runtime)
  |
  v
FAISS local vector index (faiss_index/)
  |
  | question
  v
Similarity retriever (k=3)
  |
  v
Retrieved PDF chunks + question + prompt template
  |
  v
AI21 Jurassic-2 Mid or Meta Llama 2 70B Chat
  |
  v
Answer displayed by Streamlit
```

For direct scripts:

```text
Python script
  -> boto3 Bedrock Runtime client
  -> JSON request body
  -> Bedrock invoke_model
  -> model-specific JSON response
  -> parse / print / save
```

## Working Process

### 1. AWS authentication

The scripts use `boto3.client(service_name="bedrock-runtime")`. boto3 resolves credentials from:

- environment variables,
- shared AWS credentials/config files,
- an AWS profile,
- an IAM role attached to the compute environment,
- other supported boto3 credential providers.

The default region is taken from the boto3/AWS configuration. Bedrock model availability varies by AWS Region.

### 2. Direct text generation

1. A prompt is assigned to `prompt_data`.
2. A model-specific payload dictionary is created.
3. The dictionary is serialized with `json.dumps`.
4. `invoke_model` sends the body to a `modelId`.
5. The response body is read as bytes.
6. `json.loads` converts it to a Python dictionary.
7. The model-specific output field is selected:
   - AI21: `completions[0].data.text`
   - Llama 2: `generation`
8. The result is printed.

### 3. Direct image generation

1. A descriptive image prompt is stored in `prompt_data`.
2. The prompt is placed in `text_prompts` with a weight.
3. Generation settings are added to the payload.
4. `invoke_model` sends the request to Stable Diffusion XL.
5. The response contains a base64 image string under `artifacts[0].base64`.
6. The string is decoded from base64 into image bytes.
7. The bytes are saved to `output/generated-img.png`.

### 4. PDF ingestion and vector creation

1. `PyPDFDirectoryLoader("data")` loads PDF files.
2. `RecursiveCharacterTextSplitter` divides documents into chunks.
3. The current chunk settings are:
   - `chunk_size=10000`
   - `chunk_overlap=1000`
4. `BedrockEmbeddings` sends each chunk to Amazon Titan Embed Text v1.
5. Titan returns a numerical vector for each chunk.
6. FAISS stores vectors and document text together.
7. `save_local("faiss_index")` writes the local index.

### 5. PDF question answering

1. The user enters a question in Streamlit.
2. The application loads `faiss_index`.
3. The question is converted into an embedding by the same Titan embedding model.
4. FAISS searches for the three most similar stored chunks (`k=3`).
5. `RetrievalQA` places the chunks into the prompt context.
6. The selected LLM receives the context and question.
7. The model returns an answer.
8. Streamlit displays the answer.

The current `RetrievalQA` chain type is `stuff`, which puts all retrieved chunks into one prompt.

## Terms and Concepts

| Term | Meaning in this project |
|---|---|
| Amazon Bedrock | Managed AWS service for accessing foundation models through an API. |
| Bedrock Runtime | The Bedrock API endpoint used to invoke models. The code uses `service_name="bedrock-runtime"`. |
| Foundation model | A large pre-trained model used for text, image, or embedding tasks. |
| `boto3` | AWS SDK for Python. It creates the Bedrock client and invokes models. |
| AWS CLI | Command-line tool used for AWS configuration and credential/profile management. |
| IAM | AWS identity and access management. IAM policies and roles determine whether a principal can invoke a model. |
| IAM role | Temporary AWS identity attached to a user, application, EC2 instance, ECS task, Lambda, or other AWS service. |
| AWS Region | Geographic AWS location. Bedrock model availability and pricing can vary by Region. |
| AWS profile | Named credential/configuration set in the shared AWS configuration files. |
| Credentials | Access key/secret key or temporary credentials used to authenticate AWS API requests. |
| `invoke_model` | Low-level Bedrock Runtime API operation used by the direct scripts. |
| `modelId` | Bedrock model identifier, such as `meta.llama2-70b-chat-v1`. |
| Request body | JSON payload serialized by `json.dumps` and sent to `invoke_model`. |
| `accept` | Response content type requested from Bedrock. This project uses `application/json`. |
| `contentType` | Request body content type. This project uses `application/json`. |
| Prompt | Instructions or input text sent to a model. |
| Prompt template | Reusable prompt structure with variables such as `{context}` and `{question}`. |
| Model kwargs | Model-specific generation parameters passed through LangChain, such as `maxTokens` or `max_gen_len`. |
| Token | A text unit used by a model. Models have input/output limits measured in tokens. |
| `temperature` | Sampling randomness. Lower values are usually more deterministic; higher values are usually more creative. |
| `topP` / `top_p` | Nucleus sampling value. It controls the cumulative probability mass from which the model samples. |
| `maxTokens` / `max_gen_len` | Maximum output length requested from the model. The exact parameter name depends on the model. |
| AI21 Jurassic-2 Mid | Current `app.py`/`claude.py` model choice: `ai21.j2-mid-v1`. |
| Meta Llama 2 70B Chat | Current Llama 2 model choice: `meta.llama2-70b-chat-v1`. |
| Anthropic Claude | A model family, but **not** the model used by the current `claude.py` or `get_claude_llm`. |
| Stable Diffusion XL | Text-to-image foundation model used by `stablediffusion.py`. |
| `text_prompts` | Stable Diffusion prompt list. Each item contains text and a weight. |
| Weight | Relative influence of a prompt fragment in image generation. |
| `cfg_scale` | Classifier-free guidance scale; higher values follow the prompt more strongly. |
| `seed` | Random seed used for reproducible or repeatable image generation. |
| `steps` | Number of diffusion sampling steps. More steps can improve detail but increase compute time. |
| Width / height | Generated image dimensions. The current script requests `512x512`. |
| Base64 | Text encoding used to carry binary image bytes in JSON. |
| Amazon Titan Embed Text v1 | Embedding model used by `app.py`: `amazon.titan-embed-text-v1`. |
| Embedding | Numerical vector representing semantic meaning of text. |
| Vector | A list of numbers used to compare semantic similarity. |
| Vector store | Storage that keeps document chunks and their embeddings. |
| FAISS | Facebook AI Similarity Search library used as the local vector store. |
| Local FAISS index | Files generated by `save_local("faiss_index")` and loaded by `load_local`. |
| PDF loader | Component that reads PDF files into LangChain documents. |
| Document | LangChain object containing text and optional metadata. |
| Text splitter | Component that divides documents into smaller chunks. |
| Chunk | A smaller section of a document used for embedding and retrieval. |
| Chunk size | Maximum target size of a text chunk. |
| Chunk overlap | Number of characters repeated between neighboring chunks to preserve context. |
| RAG | Retrieval-augmented generation: retrieve relevant documents, then provide them to an LLM as context. |
| Retriever | Component that searches a vector store for relevant chunks. |
| Similarity search | Search method that finds vectors most similar to the question vector. |
| `k` | Number of retrieved chunks. The project uses `k=3`. |
| `stuff` | RetrievalQA chain type that puts all retrieved documents into one prompt. |
| `RetrievalQA` | LangChain chain that retrieves context and sends it to an LLM. |
| `return_source_documents` | RetrievalQA option that requests source documents in the response. |
| Streamlit | Python web UI framework used by `app.py`. |
| LangChain | Framework used to connect loaders, splitters, embeddings, vector stores, prompts, chains, and models. |
| `BedrockEmbeddings` | LangChain wrapper for Bedrock embedding models. |
| `Bedrock` LLM wrapper | Older LangChain wrapper used by `app.py` to invoke Bedrock text models. |
| `PyPDFDirectoryLoader` | LangChain loader that reads PDFs from a directory. |
| `RecursiveCharacterTextSplitter` | Splitter that recursively attempts to split text at natural boundaries. |
| `FAISS.from_documents` | Creates a FAISS vector store from LangChain documents and embeddings. |
| `save_local` / `load_local` | FAISS methods that write/read the local vector index. |
| Hallucination | A confident model response that is unsupported or incorrect. RAG reduces but does not eliminate this risk. |
| Grounding | Supporting an answer with retrieved source context. |
| In-context learning | Using prompt context/examples to guide model behavior without model training. |
| Inference | Running a trained model to generate an output. |
| Model availability | Whether a model is enabled and accessible in a specific AWS account/Region. |
| Model access | Bedrock account-level permission/setup required before invoking a model. |
| Quota | AWS service/account limit on throughput, requests, or model usage. |
| Throttling | Request rejection caused by exceeding service throughput limits. |
| On-demand inference | Pay-per-use model invocation, when supported by the model and Region. |
| Provisioned throughput | Reserved model capacity, when available and appropriate for sustained/high-volume workloads. |
| Guardrails | Bedrock safety/content controls, not implemented by this project. |
| Knowledge Bases | Managed Bedrock RAG capability, not used by this project. |
| Agents | Managed Bedrock orchestration capability, not used by this project. |
| Fine-tuning | Training/adaptation of a model with custom data, not used by this project. |

## Setup

### 1. Requirements

- Python 3.9+ is recommended.
- An AWS account.
- An AWS Region where the selected Bedrock models are available.
- Bedrock model access enabled for the selected models.
- AWS credentials with permission to invoke Bedrock Runtime models.
- Internet access for AWS API calls and package installation.
- Enough local disk for PDFs and FAISS files.

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Windows PowerShell activation:

```powershell
.venv\Scripts\Activate.ps1
```

Windows Command Prompt activation:

```bat
.venv\Scripts\activate.bat
```

Linux/macOS activation:

```bash
source .venv/bin/activate
```

### 3. Install packages

The declared `requirements.txt` is incomplete for `app.py`. Install the direct-script dependencies plus the Streamlit/LangChain/FAISS/PDF dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install boto3 awscli streamlit numpy pypdf faiss-cpu langchain langchain-community
```

Because `app.py` imports older LangChain paths (`langchain.llms.bedrock`, `langchain.vectorstores`, `langchain.text_splitter`), the latest LangChain packages may not provide the expected APIs. A pinned historical LangChain version may be required. Review the compatibility caveats before choosing versions.

### 4. Create the PDF directory

The Streamlit app expects:

```text
AWS-Bedrock-main/
  data/
    document1.pdf
    document2.pdf
```

Create `data/` and place PDFs in it.

## AWS Configuration

You can configure credentials with:

```bash
aws configure
```

Or use environment variables:

```bash
set AWS_ACCESS_KEY_ID=...
set AWS_SECRET_ACCESS_KEY=...
set AWS_DEFAULT_REGION=...
```

PowerShell:

```powershell
$env:AWS_ACCESS_KEY_ID="..."
$env:AWS_SECRET_ACCESS_KEY="..."
$env:AWS_DEFAULT_REGION="..."
```

Linux/macOS:

```bash
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_DEFAULT_REGION="..."
```

For production, prefer an IAM role or temporary credentials instead of long-lived access keys.

The IAM principal needs permission for Bedrock Runtime model invocation. The exact policy/resource permissions depend on the AWS account, model, and Region. Do not grant broad permissions if a scoped model-specific policy is sufficient.

## Running the Project

### Direct AI21 example

```bash
python claude.py
```

This filename is misleading: the current code uses `ai21.j2-mid-v1`, not Claude.

### Direct Llama 2 example

```bash
python llama2.py
```

### Direct Stable Diffusion example

```bash
python stablediffusion.py
```

The image is written to:

```text
output/generated-img.png
```

### Streamlit PDF chat

```bash
streamlit run app.py
```

1. Open the local Streamlit URL shown in the terminal.
2. Add PDFs to `data/`.
3. Click **Vectors Update** to ingest PDFs and create `faiss_index`.
4. Enter a question.
5. Click **Claude Output** or **Llama2 Output**.

The **Claude Output** button currently calls `get_claude_llm`, but `get_claude_llm` currently constructs `ai21.j2-mid-v1`. It does not invoke Anthropic Claude.

## Model and Request Reference

| Use | Model ID | Request/response notes |
|---|---|---|
| Direct AI21 example | `ai21.j2-mid-v1` | Payload: `prompt`, `maxTokens`, `temperature`, `topP`. Response: `completions[0].data.text`. |
| Streamlit AI21 choice | `ai21.j2-mid-v1` | LangChain `model_kwargs={'maxTokens':512}`. |
| Direct Llama 2 example | `meta.llama2-70b-chat-v1` | Payload: `[INST]...[/INST]`, `max_gen_len`, `temperature`, `top_p`. Response: `generation`. |
| Streamlit Llama 2 choice | `meta.llama2-70b-chat-v1` | LangChain `model_kwargs={'max_gen_len':512}`. |
| Embeddings | `amazon.titan-embed-text-v1` | Used by `BedrockEmbeddings`. |
| Image generation | `stability.stable-diffusion-xl-v0` | Payload: `text_prompts`, `cfg_scale`, `seed`, `steps`, `width`, `height`. Response: `artifacts[0].base64`. |

Model IDs, availability, request schemas, and quotas change over time. Confirm the selected model's current AWS documentation before production use.

## Advantages

### Bedrock and boto3

- Managed model access without operating model servers.
- Multiple foundation model providers through one AWS service.
- AWS IAM, credentials, Regions, and service controls.
- Low-level API control through `invoke_model`.
- Boto3 support for AWS credential/profile/role integration.
- No need to expose third-party model API keys in application code.

### RAG application

- Answers can be grounded in local PDF context.
- PDFs remain local while only relevant text is sent to Bedrock.
- FAISS provides fast local similarity search.
- The index can be reused without re-embedding all documents.
- Retrieval reduces dependence on model memory.
- The Streamlit UI is simple to run and demonstrate.
- The same retrieval pipeline can switch between text models.

### Direct examples

- Small scripts are easy to understand.
- The request/response JSON is visible.
- Model-specific payload differences are demonstrated.
- Stable Diffusion output is saved locally for inspection.

## Disadvantages and Limitations

### General Bedrock limitations

- AWS account/model access and Region availability are required.
- API calls incur AWS charges.
- Quotas and throttling may affect usage.
- Foundation models can hallucinate.
- Model behavior, availability, and pricing change.
- Bedrock model invocation does not guarantee a particular response.
- A model may not be available in every Region or account.
- Production security requires IAM scoping, logging, monitoring, and controls.

### Project limitations

- The project is educational and not production hardened.
- `requirements.txt` does not include Streamlit, LangChain, FAISS, NumPy, or PDF dependencies.
- The application uses older LangChain import paths and APIs.
- `app.py` has a mismatched **Claude Output** label: it invokes AI21.
- `claude.py` filename and comment are misleading: it invokes AI21.
- `app.py` `get_claude_llm` has a comment that says Anthropic but constructs AI21.
- The code has no retry/backoff logic.
- The code has no explicit timeout handling.
- Errors are not handled with user-friendly messages.
- AWS credentials and Region are not validated before client creation.
- No Bedrock Guardrails are configured.
- No content filtering or moderation is implemented.
- No authentication or authorization is implemented for the Streamlit app.
- No conversation history is stored.
- The app does not validate that `faiss_index` exists before loading.
- The app does not validate that `data/` exists or contains PDFs.
- The app does not validate that the question is non-empty.
- The app writes `faiss_index` into the current working directory.
- FAISS is local and not shared across machines or instances.
- The vector index is not versioned with its source PDFs.
- The app does not detect when PDFs changed.
- The app does not store source page numbers/metadata for citations.
- The app uses `stuff`, so retrieved context may exceed model limits.
- `k=3` is fixed.
- Chunk size/overlap are fixed.
- PDF extraction quality depends on the PDF structure.
- Scanned PDFs may require OCR.
- The prompt asks for at least 250 words, even if the question does not need that length.
- The prompt contains spelling/grammar errors.
- The direct scripts print raw or parsed output but do not expose a reusable API.
- `test.json` is an example request, not an automated test.
- There are no automated tests.
- `output/` is created by `stablediffusion.py`, but the directory is not explicitly ignored by `.gitignore`.
- The project license is GPL-3.0; downstream use/distribution must follow GPL-3.0 obligations.

## Compatibility and Current-Code Caveats

### Model IDs

The model IDs in this repository are historical:

- `ai21.j2-mid-v1`
- `meta.llama2-70b-chat-v1`
- `stability.stable-diffusion-xl-v0`
- `amazon.titan-embed-text-v1`

AWS may retire models or change model access. Confirm current model IDs and availability in the AWS console/AWS documentation.

### LangChain APIs

`app.py` imports:

- `langchain_community.embeddings.BedrockEmbeddings`
- `langchain.llms.bedrock.Bedrock`
- `langchain.text_splitter.RecursiveCharacterTextSplitter`
- `langchain_community.document_loaders.PyPDFDirectoryLoader`
- `langchain.vectorstores.FAISS`
- `langchain.prompts.PromptTemplate`
- `langchain.chains.RetrievalQA`

These paths reflect older LangChain releases. Current LangChain packages often use newer module paths or newer Bedrock integrations. You may need to:

- pin a compatible historical LangChain/LangChain Community version,
- update imports to current packages,
- replace the old `Bedrock` wrapper with a current Bedrock integration,
- update FAISS and PDF loader imports,
- test request schemas and response parsing.

Do not assume that `pip install -U` will preserve this code's behavior.

### Package declarations

`requirements.txt` only declares:

```text
boto3
awscli
```

`app.py` additionally requires Streamlit, NumPy, LangChain, LangChain Community, FAISS, and a PDF parsing dependency. The install command in this README installs them, but package versions should be pinned for reproducible builds.

### Claude naming

The project calls the AI21 model "Claude" in:

- `claude.py`
- the Streamlit button label
- `get_claude_llm`
- comments

The current code does not invoke Anthropic Claude. To use Claude, update the model ID and request/response schema to a currently supported Anthropic Bedrock model and verify the current Bedrock API.

## Troubleshooting

### `NoCredentialsError`

- Run `aws configure`.
- Confirm environment variables/profile.
- Confirm an IAM role is attached when running on AWS compute.
- Do not commit credentials.

### `UnrecognizedClientException` or invalid/expired credentials

- Refresh temporary credentials.
- Check the AWS profile and Region.
- Re-run `aws sts get-caller-identity` if available.

### `AccessDeniedException`

- Confirm IAM permissions for Bedrock Runtime invocation.
- Confirm model access is enabled.
- Confirm the model is available in the configured Region.
- Confirm the model ARN/resource scope in the IAM policy.

### Model not found or model not supported

- Verify the model ID.
- Verify model availability in the configured Region.
- Check whether the model has been retired or changed.
- Confirm model access for the AWS account.

### `ThrottlingException`

- Reduce request frequency.
- Add exponential backoff/retry.
- Request a quota increase if appropriate.
- Use provisioned throughput for sustained production workloads when available.

### `ValidationException`

- Check model-specific request field names.
- Check parameter ranges.
- Check prompt length and output limits.
- Check JSON serialization.

### `ModuleNotFoundError`

- Activate the virtual environment.
- Install all application dependencies, not only `requirements.txt`.
- Check the LangChain version/import path.

### `faiss_index` not found

- Run **Vectors Update** first.
- Confirm the current working directory.
- Confirm `faiss_index` was created.

### `data/` has no PDFs

- Create `data/`.
- Add PDF files.
- Run **Vectors Update**.

### PDF text is poor or missing

- The PDF may be scanned or image-only.
- Use OCR before ingestion.
- Check whether PDF extraction preserves tables/headings.
- Adjust chunk size/overlap.

### Streamlit app uses the wrong model label

- **Claude Output** currently invokes AI21.
- Rename the UI button or update the code to a supported Claude model.

## Resources

### Official AWS resources

- [Amazon Bedrock](https://aws.amazon.com/bedrock/)
- [Amazon Bedrock Documentation](https://docs.aws.amazon.com/bedrock/)
- [Bedrock API Reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/welcome.html)
- [Bedrock Runtime API Reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_Operations_Amazon_Bedrock_Runtime.html)
- [Bedrock Model Access](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html)
- [Bedrock Supported Models](https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html)
- [Bedrock Regions](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-regions.html)
- [Bedrock Security and IAM](https://docs.aws.amazon.com/bedrock/latest/userguide/security-iam.html)
- [Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)
- [Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [Bedrock Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html)
- [Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [AWS CLI](https://aws.amazon.com/cli/)
- [AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [AWS Shared Configuration and Credentials Files](https://docs.aws.amazon.com/sdkref/latest/guide/file-format.html)

### Official SDK and framework resources

- [boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
- [boto3 Bedrock Runtime Client](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/bedrock-runtime.html)
- [AWS SDK for Python Credential Configuration](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/credentials.html)
- [LangChain Documentation](https://python.langchain.com/docs/get_started/introduction)
- [LangChain AWS Integrations](https://python.langchain.com/docs/integrations/providers/aws/)
- [LangChain Community](https://python.langchain.com/docs/integrations/providers/)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [FAISS GitHub](https://github.com/facebookresearch/faiss)
- [PyPDF Documentation](https://pypdf.readthedocs.io/)

### Model/provider resources

- [AI21 on Amazon Bedrock](https://aws.amazon.com/bedrock/ai21/)
- [Meta Llama on Amazon Bedrock](https://aws.amazon.com/bedrock/meta/)
- [Anthropic Claude on Amazon Bedrock](https://aws.amazon.com/bedrock/anthropic/)
- [Amazon Titan on Amazon Bedrock](https://aws.amazon.com/bedrock/titan/)
- [Stability AI on Amazon Bedrock](https://aws.amazon.com/bedrock/stability-ai/)
- [Amazon Bedrock Model Catalog](https://aws.amazon.com/bedrock/models/)

### Local project resources

- `app.py`
- `claude.py`
- `llama2.py`
- `stablediffusion.py`
- `test.json`
- `requirements.txt`
- `LICENSE`

## License

This project is licensed under the GNU General Public License v3.0. See `LICENSE`.
