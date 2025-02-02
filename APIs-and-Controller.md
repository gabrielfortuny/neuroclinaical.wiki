## **APIs Overview**
The application interacts with a backend server hosting a **Large Language Model (LLM)** via API calls. The primary APIs include:

### **LLM API**
- **Endpoint**: `POST /summary`
- **Description**: Takes extracted text and generates a summary with numerical data.

## **Skeletal Controllers Overview**
Controllers in the app handle user interactions, API requests, and data storage. The key controllers include:

### **1. DocumentController**
Handles document upload, text extraction, and local storage

### **2. SummarizationController**
Handles sending extracted text to the LLM and receiving the summary and numerical data.