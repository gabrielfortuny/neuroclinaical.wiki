# **APIs and Controller**

## API

The application interacts with a backend server hosting a Large Language Model (LLM) via API calls. The primary APIs include:

1. **LLM API**
    - **Endpoint**: `GET /summary`
    - **Input**: Takes extracted text
    - **Output**: Returns summary and numerical data in JSON format.

## **Controllers**

Controllers in the app handle user interactions, API requests, and data storage. The key controllers include:

**1. DocumentController**
    - **Description:** Handles document upload, text extraction, and local storage.

**2. SummarizationController**
    - **Description:** Handles sending extracted text to the LLM and receiving the summary and numerical data.
