# Linux AI Support Assistant

A Retrieval-Augmented Generation (RAG) support assistant built with **Langflow**, **Ollama**, and **Pinecone**. It answers Linux-related questions using a small curated knowledge base and can use conversation history to understand follow-up questions.

> **Project for:** IMESH — AI Engineering Intern Technical Assignment  
> **Selected topic:** Linux Basics

---

## 1. What I Built

I built a Linux AI Support Assistant that retrieves relevant information from a Linux knowledge base before generating an answer. The workflow uses Langflow to connect document loading, text splitting, embeddings, Pinecone retrieval, prompt templates, and a locally hosted Ollama model. A Smart Router separates greetings, supported Linux questions, and unrelated requests. Message History provides conversation context so follow-up questions can refer to earlier messages. The answer prompt is configured for strict knowledge-base grounding: when the retrieved information is missing or insufficient, the assistant should decline rather than guess.

## 2. Architecture

### Knowledge ingestion and indexing

```text
Knowledge files
      |
      v
   Read File
      |
      v
  Split Text
      |
      +--------------------+
      |                    |
      v                    v
Ollama Embeddings      Text chunks
      |                    |
      +---------+----------+
                |
                v
             Pinecone
        (vector index/namespace)
```

### Question answering

```text
User question
      |
      v
  Chat Input
      |
      v
 Smart Router
      |
      +---- Greeting / unsupported route
      |
      +---- Linux support route
                 |
                 +---- Message History (retrieve)
                 |
                 +---- Pinecone similarity search
                              |
                              v
                       Retrieved context
                              |
                              v
                        Prompt Template
                    (context + history + question)
                              |
                              v
                          Ollama LLM
                              |
                              v
                         Chat Output
                              |
                              v
                    Message History (store)
```

The diagram is a logical overview. The exported Langflow workflow JSON is the definitive record of the exact component connections.

## 3. Technology Used

| Technology | Purpose |
|---|---|
| **Langflow** | Visual workflow orchestration and component connections |
| **Ollama** | Local model inference and text embeddings |
| **Llama 3.1 8B** | Local language model configured in the Ollama component |
| **nomic-embed-text** | Embedding model configured for document and query embeddings |
| **Pinecone** | Vector storage and similarity search over the Linux knowledge base |
| **Message History** | Conversation context for follow-up questions |
| **Smart Router** | Routes greetings, Linux-related questions, and unrelated requests |

Model names and Pinecone index/namespace values should be checked against the exported flow before publishing, especially if the local configuration has changed.

## 4. Knowledge Base

The assistant uses four Linux-focused source files loaded through Langflow's **Read File** component. The files cover topics such as:

- Linux fundamentals
- Linux commands
- Linux users and permissions
- Linux troubleshooting

The documents are split into chunks before embedding and indexing. The current Split Text settings shown during development are:

| Setting | Value |
|---|---:|
| Chunk size | 800 |
| Chunk overlap | 120 |

Update the filenames below to match the actual files included in the repository:

```text
knowledge/
├── <linux-fundamentals-file>
├── <linux-commands-file>
├── <linux-users-permissions-file>
├── <linux-processes-services-file>
└── <linux-troubleshooting-file>
```



## 5. Prompt and Grounding Behaviour

The answer-generation prompt is designed to:

1. Answer only when the retrieved knowledge contains relevant and sufficient information.
2. Use conversation history to resolve references and follow-up questions, not as an independent factual source.
3. Ignore irrelevant retrieved chunks.
4. Avoid fabricating commands, package names, configuration steps, facts, or citations.
5. Return a fixed refusal when the knowledge base does not contain enough information:

> I couldn't find sufficient information in my knowledge base.

The Smart Router classifies the request; the answer prompt performs the knowledge-grounding check. Routing a question to the Linux route does not by itself mean the knowledge base can answer it.

## 6. How to Run

### Prerequisites

- Python environment with Langflow installed
- Ollama installed and running locally
- The configured Ollama language and embedding models pulled locally
- Pinecone account and a configured index/namespace
- The Linux knowledge files used by the workflow

### Start Ollama

Start the Ollama service using the method appropriate for your operating system. Confirm that its local API is reachable at the URL configured in the Langflow Ollama components (the development flow used `http://127.0.0.1:11434`).

Pull the required models if they are not already present. Use the exact model tags configured in the exported workflow; the names below reflect the configuration observed during development:

```bash
ollama pull llama3.1:8b
ollama pull nomic-embed-text
```

### Start Langflow

Activate the Python environment in which Langflow is installed, then start Langflow:

```bash
source .venv/bin/activate
langflow run
```

If your environment or installation path differs, activate that environment instead. Open the local Langflow address printed by the command.

### Import and configure the workflow

1. Open Langflow.
2. Import `langflow/workflow.json` using the import option available in your Langflow version.
3. Confirm that the Read File component points to the included knowledge files.
4. Confirm the Ollama model and embedding model names and the Ollama base URL.
5. Configure the Pinecone API key securely and verify the index and namespace.
6. Ensure the Pinecone index was populated with embeddings from the same embedding model used for query embedding.
7. Run the flow in the Playground and test the questions below.

>


## 8. Screenshots

Add screenshots of the actual implementation to the `screenshots/` directory. Suggested files:

```text
screenshots/
├── workflow-overview.png
├── test-1-linux-definition-follow-up.png
└── test-2-refusal.png
```



## 9. What I Learned

During this project, I worked with:

- Building and connecting components in Langflow.
- Preparing documents for retrieval using text chunking and embeddings.
- Using a vector database for semantic search.
- Connecting a locally hosted LLM through Ollama.
- Writing prompts that distinguish retrieved evidence from conversation context.
- Using conversation history and conditional routing in a support workflow.
- Testing unsupported questions and improving refusal behaviour to reduce unsupported answers.

## 10. Repository Structure

The submission repository should follow this structure (replace the placeholder knowledge filenames with the real source filenames):

```text
imesh-linux-ai-support-assistant/ 
├── README.md
├── langflow/
│   └── workflow.json
├── knowledge/
│   ├── <linux-fundamentals-file>
│   ├── <linux-commands-file>
│   ├── <linux-users-permissions-file>
│   └── <linux-troubleshooting-file>
└── screenshots/
    ├── workflow-overview.png
    ├── test-1-linux-definition-follow-up.png
    └── test-2-refusal.png


