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

# **Engine Architecture:**
![image](https://github.com/user-attachments/assets/51eb5f03-b153-4aeb-8b87-5715c26985aa)

## *The Main Handler*
The Main Handler is responsible for receiving queries from the Frontend in the form of 2 types of HTTP requests: Search and Analyze. The payload of the HTTP request will contain the file text the user wants to search or analyze, as well as a string indicating Search or Analyse functionality (Sent as a JSON). The main handler will break up the text with a known delimiter in the text and attach an appropriate prompt to each piece of text. It will then call the response handler with the Network info, broken-up text, and queries attached.

## *Response Handler*
The application allows users to upload documents and supplementary materials from their phone, storing them within the app for future reference. Upon upload, the app extracts plaintext and images from the document and stores them locally before transmitting the extracted content to a server hosting a large language model (LLM). The server processes this data and returns a summarized version of the text along with any numerical data in JSON format. For smaller queries, the application employs rule-based parsing to extract specific information, such as "day 1" to "day 3," ensuring quick and efficient retrieval of structured data. This allows users to get targeted insights without relying solely on full LLM processing.

Sample supplementary materials upload
<img width="506" alt="Screenshot 2025-02-02 at 3 53 28 PM" src="https://github.com/user-attachments/assets/8eeae2a7-41c7-4ccb-8ee2-40f57f42bc81" />


The LLM will return a summary of the text in JSON format to show the most relevant clinical details. It will also return a list of all of the seizures in the text, the seizure onset zone per seizure in text, and the drug information per day. It will graph the information to include seizure onset zone from report in graphical format, drug information from report in graphical format, analyze drug onset and offset and put into several day graph.

## *The LLM*
Locally accessible endpoint for queries. Receives queries an replies (Black Box).





Scalp EEG:

Occasional left temporal slowing, indicative of underlying focal neuronal dysfunction.
Occasional left anterior temporal sharp waves, maximal at F7/T3.
F7/T3 sharp waves on the scalp EEG corresponded to broad discharges involving LAM1/2, LAH1/2, LMH1/2, LPH1/2, with likely lead-in at LAH1/2 and spread to LAI.
Intracranial EEG:

Frequent spikes at LAH1/2 and LMH1/2, sometimes occurring in brief runs.
Occasional spikes at LAM7/8, LAH7/8, LMH8-10, LPH9/10.
Occasional spikes at LAC7/8, LOF5-8.
Multiple left mesial temporal onset seizures with stimulation during mapping of stereoelectrodes.
On Day 1 and Day 2, likely subclinical seizures were recorded with onset in or close to LPC7, with near-instantaneous involvement of LOF7 and LOC6. These were not seen subsequently, despite medication wean. No spontaneous mesial temporal seizures were observed.