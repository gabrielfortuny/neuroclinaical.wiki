# **Storyboard:**
![image](https://github.com/user-attachments/assets/4ae0f428-dc0c-4bf1-81d2-3d0fb500b17f)
![image](https://github.com/user-attachments/assets/3e0cd8c9-2506-4f50-a224-d1ae9409fe28)
![image](https://github.com/user-attachments/assets/9319b7b5-ec3a-43b8-8fdb-e2a3048fae48)

# **Getting Started:**

## *IronPDF*
IronPDF will be used locally to extract images and text from any PDFs received. This is for the Frontend.

https://ironpdf.com/python/

## *Docx2TXT*
Docx2txt will be used locally to extract images and text from any Docx files received. This is for the Frontend.

https://pypi.org/project/docx2txt/

## *DeepSeek-r1:32b Through Ollama*
We will be using a DeepSeek instance for all LLM Processing of the data. This is for the Backend. 

https://ollama.com/library/deepseek-r1

## *PythonKit*
Allows running of Python Scripts in Swift. This will be for the Frontend.

https://github.com/pvieito/PythonKit

# **Model and Engine Architecture:**
![image](https://github.com/user-attachments/assets/51eb5f03-b153-4aeb-8b87-5715c26985aa)

## *The Main Handler*
The Main Handler is responsible for receiving queries from the Frontend in the form of 2 types of HTTP requests: Search and Analyze. The payload of the HTTP request will contain the file text the user wants to search or analyze, as well as a string indicating Search or Analyse functionality (Sent as a JSON). The main handler will break up the text with a known delimiter in the text and attach an appropriate prompt to each piece of text. It will then call the response handler with the Network info, broken-up text, and queries attached.

## *Response Handler*
The response handler is a collection of functions doing a single feature. It will function differently depending on the query type but is always responsible for responding. Given "Search" it will query the LLM and give up control to the Search Validator. 


The app will receive documents already on the phone and include it in its app storage. It will then extract plaintext and images from the document before sending it to a server which will be hosting an LLM. The LLM will return a summary of the text as well as the numerical data in JSON format. Following this the app will than provide a new feature for already summarized documents that allow for a search functionality. essentially it will resubmit the plaintext of the document and send alongside it a question that the server will than use to append to its query so that a new summary is provided where the summary is fine tuned to be about the search result as well as providing quotes and links to the text so that the clinician can see where the summary is coming from. Before it does there will be some validation to make sure the summary sent by the LLM did not hallucinate (still a theoretical concept).

The application allows users to upload documents from their phone, storing them within the app for future reference. Upon upload, the app extracts plaintext and images from the document and stores them locally before transmitting the extracted content to a server hosting a large language model (LLM). The server processes this data and returns a summarized version of the text along with any numerical data in JSON format.

Once a document has been summarized, the app provides an advanced search functionality. This feature enables users to submit specific questions related to the document’s content. The plaintext of the document, along with the user’s query, is sent to the server, where the LLM refines its response to generate a new summary tailored to the search query. This refined summary includes direct quotes and references from the original text, allowing users to verify the source of the summarized information.

To ensure the reliability of the generated summaries, a validation mechanism is incorporated before presenting the final result. This mechanism aims to detect potential hallucinations in the LLM’s output, though this aspect remains an evolving concept. By combining document storage, text extraction, summarization, and intelligent querying, the app enhances accessibility and usability of complex documents, making it particularly valuable for clinicians and other professionals who require quick and reliable insights from large bodies of text.