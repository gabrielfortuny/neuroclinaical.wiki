## **APIs Overview**
The application interacts with a backend server hosting a **Large Language Model (LLM)** via API calls. The primary APIs include:

1. **Summarization API** – Processes the extracted text and returns a summarized version along with numerical data.
2. **Search API** – Allows querying specific information from a summarized document.

### **1. API Summary**
- **Endpoint**: `POST /query` with summary = True
- **Description**: Takes extracted text and generates a summary with numerical data.

### **2. API Search**
- **Endpoint**: `POST /query` with summary = False
- **Description**: Allows a user to submit a question regarding the document, appending it to the LLM query for a refined summary.

---

## **Controllers Overview**
Controllers in the app handle user interactions, API requests, and data storage. The key controllers include:

### **1. DocumentController**
Handles document upload, text extraction, and local storage

### **2. SummarizationController**
Handles sending extracted text to the LLM and receiving the summary.

### **3. SearchController**
Handles user queries, refining the document summary.

## **Flow of the Application**
1. **User uploads a document** → The document is stored and text is extracted.
2. **Summarization request is sent** → The LLM generates a summary and extracts numerical data.
3. **User performs a search** → The refined summary is returned with contextual references.