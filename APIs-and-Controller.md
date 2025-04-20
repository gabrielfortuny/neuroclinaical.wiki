# **APIs and Controller**

## API

The application interacts with a backend server hosting a Large Language Model (LLM) via API calls to a backend that makes requests to the LLM (locally hosted on a separate port). The primary APIs include:

1. **LLM API (Restricted to calls from Primary Backend API)**
    - **Endpoint**: `GET /api/generate`
    - **Input**: Takes extracted text
    - **Output**: Returns an answer as any LLM

We run the models using Ollama, meaning we have the modularity to switch out models easily. While we started with DeepSeek, we pivoted to use the Gemma model. Theoretically speaking, any model can be switched in based on admin preferences. Stronger models lead to significantly improved accuracy.

2. **Primary Backend API**
    - We documented this in a standardized OpenAPI format located in: [Endpoints documented](https://github.com/gabrielfortuny/neuroclinaical/blob/main/docs/openapi.yaml)

We explore the usage of these endpoints in our controllers section, which describes how we manage requests to different endpoints.

## **Controllers**

Controllers in the app handle user interactions, API requests, and data storage. The key controllers include:

**1. DocumentController**
    - **Description:** Handles document upload, text extraction, and local storage.


**2. SummarizationController**
    - **Description:** Handles sending extracted text to the LLM and receiving the summary and numerical data.
