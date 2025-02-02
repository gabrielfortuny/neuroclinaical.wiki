# **Storyboard:**
![image](https://github.com/user-attachments/assets/4ae0f428-dc0c-4bf1-81d2-3d0fb500b17f)
![image](https://github.com/user-attachments/assets/3e0cd8c9-2506-4f50-a224-d1ae9409fe28)
![image](https://github.com/user-attachments/assets/9319b7b5-ec3a-43b8-8fdb-e2a3048fae48)

# **Getting Started:**

## *IronPDF*
IronPDF will be used locally to extract images and text from any PDFs received. 

https://ironpdf.com/python/

## *Docx2TXT*
Docx2txt will be used locally to extract images and text from any Docx files received.

https://pypi.org/project/docx2txt/

## *DeepSeek-r1:32b*
We will be using a DeepSeek instance for all LLM Processing of the data. 

https://ollama.com/library/deepseek-r1

## *PythonKit*
Allows running of Python Scripts in Swift

https://github.com/pvieito/PythonKit

# **Engine Architecture:**
![image](https://github.com/user-attachments/assets/51eb5f03-b153-4aeb-8b87-5715c26985aa)

## *The Main Handler*
The Main Handler is responsible for receiving queries from the Frontend in the form of 2 types of HTTP requests: Search and Analyze. The payload of the HTTP request will contain the file text the user wants to search or analyze, as well as a string indicating Search or Analyse functionality (Sent as a JSON). The main handler will break up the text with a known delimiter in the text and attach an appropriate prompt to each piece of text. It will then call the response handler with the Network info, broken-up text, and queries attached.

## *Response Handler*
The response handler is a collection of functions doing a single feature. It will function differently depending on the query type but is always responsible for responding. Given "Search" it will query the LLM and give up control to the Search Validator. The Search Validator  