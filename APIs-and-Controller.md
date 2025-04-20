# **APIs and Controller**

## API

The application interacts with a backend server hosting a Large Language Model (LLM) via API calls to a backend that makes requests to the LLM (locally hosted on a separate port). The primary APIs include:

1. **LLM API (Restricted to calls from Primary Backend API)**
    - **Endpoint**: `GET /api/generate`
    - **Input**: Takes extracted text
    - **Output**: Returns an answer as any LLM

We run the models using Ollama, meaning we have the modularity to switch out models easily. While we started with DeepSeek, we pivoted to use the Gemma model. Theoretically speaking, any model can be switched in based on admin preferences. Stronger models lead to significantly improved accuracy.

2. **Primary Backend API**
    - We documented this in a standardized OpenAPI format. These can be opened up with the tool Swagger for a descriptive UI: [Endpoints documented](https://github.com/gabrielfortuny/neuroclinaical/blob/main/docs/openapi.yaml)

The primary backend endpoints can be broken up into several prefixes with defined functionalities:
* Prefix `/user/` Which is responsible for user registration, user data updates, and user login.
* Prefix `/reports/` Which is responsible for uploading reports, analyzing them, fetching data associated with them, and images.
* Prefix `/chat/` Which is responsible for sending specific queries about reports for analysis.
* Prefix `/patients/` Which is responsible for creating patients and fetching their data, independent of which report that data may belong to.
* Prefix `/supplementary/` Allows for the upload and fetching of non-analyzed materials that a user wishes to associate with a patient.

## **Controllers**

Controllers in the app handle user interactions, API requests, and data storage. The key controllers include:

**1. DocumentController**
    - **Description:** Handles document upload, text extraction, and local storage.


**2. SummarizationController**
    - **Description:** Handles sending extracted text to the LLM and receiving the summary and numerical data.
