### **APIs and Controllers Explanation for the Document Summarization App**

This document outlines the API structure and controller logic for the document summarization app. The app allows users to upload documents, extract text, summarize content using an LLM, and perform refined searches with contextual validation.

---

## **APIs Overview**
The application interacts with a backend server hosting a **Large Language Model (LLM)** via API calls. The primary APIs include:

1. **Document Upload API** – Accepts a file, extracts text, and stores the document.
2. **Summarization API** – Processes the extracted text and returns a summarized version along with numerical data.
3. **Search API** – Allows querying specific information from a summarized document.
4. **Validation API** – Ensures that the summary and search results align with the original content.

### **1. Document Upload API**
- **Endpoint**: `POST /upload`
- **Description**: Receives a document, extracts plaintext and images, and stores it for future use.
- **Request:**
  ```json
  {
    "file": "base64-encoded-file"
  }
  ```
- **Response:**
  ```json
  {
    "documentId": "12345",
    "status": "stored",
    "extractedText": "Full document content..."
  }
  ```

---

### **2. Summarization API**
- **Endpoint**: `POST /summarize`
- **Description**: Takes extracted text and generates a summary with numerical data.
- **Request:**
  ```json
  {
    "documentId": "12345",
    "text": "Full document content...",
    "includeNumbers": true
  }
  ```
- **Response:**
  ```json
  {
    "summary": "This document discusses...",
    "numericalData": {
      "count": 5,
      "values": [3.2, 5.6, 7.1]
    }
  }
  ```

---

### **3. Search API (Refined Summarization)**
- **Endpoint**: `POST /search`
- **Description**: Allows a user to submit a question regarding the document, appending it to the LLM query for a refined summary.
- **Request:**
  ```json
  {
    "documentId": "12345",
    "query": "What are the main symptoms mentioned?",
    "originalText": "Full document content..."
  }
  ```
- **Response:**
  ```json
  {
    "refinedSummary": "The document discusses headaches and dizziness...",
    "references": [
      {
        "quote": "The patient reported frequent headaches.",
        "position": "paragraph 3"
      }
    ]
  }
  ```

---

### **4. Validation API**
- **Endpoint**: `POST /validate`
- **Description**: Ensures the LLM’s generated summaries are factually correct based on the original document.
- **Request:**
  ```json
  {
    "documentId": "12345",
    "summary": "The patient has diabetes and hypertension."
  }
  ```
- **Response:**
  ```json
  {
    "isValid": true,
    "confidenceScore": 0.92
  }
  ```

---

## **Controllers Overview**
Controllers in the app handle user interactions, API requests, and data storage. The key controllers include:

### **1. DocumentController**
Handles document upload, text extraction, and local storage.

**Key Functions:**
```swift
class DocumentController {
    func uploadDocument(fileData: Data, completion: @escaping (String?) -> Void) {
        let url = URL(string: "https://api.example.com/upload")!
        var request = URLRequest(url: url)
        request.httpMethod = "POST"
        request.addValue("application/json", forHTTPHeaderField: "Content-Type")
        
        let payload = ["file": fileData.base64EncodedString()]
        request.httpBody = try? JSONSerialization.data(withJSONObject: payload)
        
        URLSession.shared.dataTask(with: request) { data, _, _ in
            guard let data = data else { return }
            let response = try? JSONDecoder().decode([String: String].self, from: data)
            completion(response?["documentId"])
        }.resume()
    }
}
```

---

### **2. SummarizationController**
Handles sending extracted text to the LLM and receiving the summary.

**Key Functions:**
```swift
class SummarizationController {
    func summarize(documentId: String, text: String, completion: @escaping (SummaryResponse?) -> Void) {
        let url = URL(string: "https://api.example.com/summarize")!
        var request = URLRequest(url: url)
        request.httpMethod = "POST"
        request.httpBody = try? JSONSerialization.data(withJSONObject: ["documentId": documentId, "text": text])

        URLSession.shared.dataTask(with: request) { data, _, _ in
            guard let data = data else { return }
            let summary = try? JSONDecoder().decode(SummaryResponse.self, from: data)
            completion(summary)
        }.resume()
    }
}
```

---

### **3. SearchController**
Handles user queries, refining the document summary.

**Key Functions:**
```swift
class SearchController {
    func search(documentId: String, query: String, completion: @escaping (RefinedSummaryResponse?) -> Void) {
        let url = URL(string: "https://api.example.com/search")!
        var request = URLRequest(url: url)
        request.httpMethod = "POST"
        request.httpBody = try? JSONSerialization.data(withJSONObject: ["documentId": documentId, "query": query])

        URLSession.shared.dataTask(with: request) { data, _, _ in
            guard let data = data else { return }
            let refinedSummary = try? JSONDecoder().decode(RefinedSummaryResponse.self, from: data)
            completion(refinedSummary)
        }.resume()
    }
}
```

---

### **4. ValidationController**
Handles checking LLM-generated content against the original document.

**Key Functions:**
```swift
class ValidationController {
    func validateSummary(documentId: String, summary: String, completion: @escaping (ValidationResponse?) -> Void) {
        let url = URL(string: "https://api.example.com/validate")!
        var request = URLRequest(url: url)
        request.httpMethod = "POST"
        request.httpBody = try? JSONSerialization.data(withJSONObject: ["documentId": documentId, "summary": summary])

        URLSession.shared.dataTask(with: request) { data, _, _ in
            guard let data = data else { return }
            let validation = try? JSONDecoder().decode(ValidationResponse.self, from: data)
            completion(validation)
        }.resume()
    }
}
```

---

## **Flow of the Application**
1. **User uploads a document** → The document is stored and text is extracted.
2. **Summarization request is sent** → The LLM generates a summary and extracts numerical data.
3. **User performs a search** → The refined summary is returned with contextual references.
4. **Validation is performed** → The summary is checked for hallucinations before being displayed.

---

This structured API and controller explanation provides a clear breakdown of how data flows within the app, ensuring developers can integrate and extend functionality efficiently. Let me know if you need modifications! 🚀