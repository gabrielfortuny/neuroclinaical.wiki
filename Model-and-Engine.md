<!-- # **Storyboard:**

![image](https://github.com/user-attachments/assets/4ae0f428-dc0c-4bf1-81d2-3d0fb500b17f)
![image](https://github.com/user-attachments/assets/3e0cd8c9-2506-4f50-a224-d1ae9409fe28)
![image](https://github.com/user-attachments/assets/9319b7b5-ec3a-43b8-8fdb-e2a3048fae48)

# **Engine Architecture:**

![image](https://github.com/user-attachments/assets/51eb5f03-b153-4aeb-8b87-5715c26985aa)

## _The Main Handler_

The Main Handler is responsible for receiving queries from the Frontend in the form of 2 types of HTTP requests: Search and Analyze. The payload of the HTTP request will contain the file text the user wants to search or analyze, as well as a string indicating Search or Analyse functionality (Sent as a JSON). The main handler will break up the text with a known delimiter in the text and attach an appropriate prompt to each piece of text. It will then call the response handler with the Network info, broken-up text, and queries attached.

## _Response Handler_

The application allows users to upload documents and supplementary materials from their phone, storing them within the app for future reference. Upon upload, the app extracts plaintext and images from the document and stores them locally before transmitting the extracted content to a server hosting a large language model (LLM). The server processes this data and returns a summarized version of the text along with any numerical data in JSON format. For smaller queries, the application employs rule-based parsing to extract specific information, such as "day 1" to "day 3," ensuring quick and efficient retrieval of structured data. This allows users to get targeted insights without relying solely on full LLM processing.

The LLM will return a summary of the text in JSON format to show the most relevant clinical details. It will also return a list of all of the seizures in the text, the seizure onset zone per seizure in text, and the drug information per day. It will graph the information to include seizure onset zone from report in graphical format, drug information from report in graphical format, analyze drug onset and offset and put into several day graph.

## _The LLM_

The LLM (Large Language Model) is a locally accessible endpoint designed to process user queries and return relevant clinical data. This system operates as a black box, where the LLM receives structured queries and produces precise responses, all while maintaining confidentiality and processing efficiency. The LLM's key responsibilities and features include:

Text Processing: The LLM processes plaintext extracted from documents uploaded by users, which may contain medical reports, seizure data, drug details, and clinical notes. The LLM parses this text to identify key clinical information, such as seizure details, drug information, and onset/offset data.

Summarization and Insight Extraction:
The LLM is tasked with summarizing large medical documents and returning the most relevant clinical details in JSON format. This summary includes key insights like seizure types, frequencies, onset zones, and drug-related information.
It extracts and organizes all relevant seizures and drug treatments mentioned in the report, ensuring the user can access both a quick overview and more granular details.

Seizure and Drug Data Extraction:
Seizure Analysis: The LLM identifies and lists each seizure mentioned in the text. For each seizure, it provides data such as the seizure onset zone, seizure classification, and related clinical findings.
Drug Information: The LLM extracts information on drug treatments administered during the study period, including dosage, timing (onset and offset), and any specific outcomes or side effects.

Graphical Representation:
Seizure Onset Zone: The LLM generates a graphical representation of the seizure onset zone for each reported seizure. This visualizes the spatial distribution of seizures and can be integrated into the application for enhanced user interpretation.
Drug Information Graphs: A graph is generated that visualizes the drug information across the study period. The graph shows the onset and offset of drug treatments, helping to identify trends in seizure control relative to drug administration.
Drug Efficacy Over Time: The LLM also analyzes the effects of the drugs over multiple days, generating a series of graphs that show drug efficacy and correlation with seizure occurrences. This includes identifying drug onset and offset times, and visualizing any gaps in drug administration or fluctuations in seizure activity.

Structured Data Outputs:
The system returns structured data in JSON format, including the list of seizures, their onset zones, and relevant drug information for each day. This data can be used for further analysis or visualization by the user, as well as for comparison against other data points.

Continuous Learning:
The LLM incorporates continuous feedback loops to improve its processing accuracy over time, especially with regard to domain-specific medical terminology and context. It learns from each processed report to refine its understanding of seizure dynamics, drug interactions, and other clinical phenomena, making it more efficient in subsequent use cases. -->

# Model and Engine

<img width="1052" alt="Screenshot 2025-04-22 at 8 19 21 PM" src="https://github.com/user-attachments/assets/ccd33c6a-59f6-4f94-9f37-55df4b1fe168" />

The backend is implemented with three docker container services: a Flask app, PostgreSQL database, and Ollama instance. The Docker engine quickly starts up the services together according to the specification in [`docker-compose.yml`](https://github.com/gabrielfortuny/neuroclinaical/blob/main/docker-compose.yml)

## Flask

The Flask app is in charge of completing all API requests that come from either the iOS or Web frontend clients. The complete OpenAPI documentation for the frontend and backend to communicate can be found in [`docs/openapi.yaml`](https://github.com/gabrielfortuny/neuroclinaical/blob/main/docs/openapi.yaml). The API endpoints are implemented in the `backend/app/routes` directory:

- [`backend/app/routes/users.py`](https://github.com/gabrielfortuny/neuroclinaical/blob/main/backend/app/routes/users.py)
- [`backend/app/routes/patients.py`](https://github.com/gabrielfortuny/neuroclinaical/blob/main/backend/app/routes/patients.py)
- [`backend/app/routes/reports.py`](https://github.com/gabrielfortuny/neuroclinaical/blob/main/backend/app/routes/reports.py)
- [`backend/app/routes/supplemental_materials.py`](https://github.com/gabrielfortuny/neuroclinaical/blob/main/backend/app/routes/supplemental_materials.py)
- [`backend/app/routes/chats.py`](https://github.com/gabrielfortuny/neuroclinaical/blob/main/backend/app/routes/chats.py)

### Report Information Extraction

When a Long-Term Monitoring report is uploaded to the backend, the [upload handler](https://github.com/gabrielfortuny/neuroclinaical/blob/539fe9e93f962d9063f22a661f88aa67cbe4c9ff/backend/app/services/data_upload/uploadHandlers.py#L20) passes the file along to multiple parts of the backend for processing:

- [Images are extracted from the file to be saved for display](https://github.com/gabrielfortuny/neuroclinaical/blob/539fe9e93f962d9063f22a661f88aa67cbe4c9ff/backend/app/services/data_upload/uploadHandlers.py#L40)
- [Plain text is extracted](https://github.com/gabrielfortuny/neuroclinaical/blob/539fe9e93f962d9063f22a661f88aa67cbe4c9ff/backend/app/services/data_upload/uploadHandlers.py#L21)
- [The LLM processes the plain text, summarizing the important clinical insights](https://github.com/gabrielfortuny/neuroclinaical/blob/539fe9e93f962d9063f22a661f88aa67cbe4c9ff/backend/app/services/data_upload/nlpRequestHandler.py#L19)
- The LLM extracts quantitative [seizure](https://github.com/gabrielfortuny/neuroclinaical/blob/539fe9e93f962d9063f22a661f88aa67cbe4c9ff/backend/app/services/data_upload/nlpRequestHandler.py#L84) and [drug](https://github.com/gabrielfortuny/neuroclinaical/blob/539fe9e93f962d9063f22a661f88aa67cbe4c9ff/backend/app/services/data_upload/nlpRequestHandler.py#L137) data for visualization later
- [The quantitative data is validated in case of incorrect formatting](https://github.com/gabrielfortuny/neuroclinaical/blob/main/backend/app/services/data_upload/nlpValidationHandlers.py)

### Data Visualization

When the user requests to see data visualizations for a patient:

- [The graph generation handler requests the relevant data from the database](https://github.com/gabrielfortuny/neuroclinaical/blob/539fe9e93f962d9063f22a661f88aa67cbe4c9ff/backend/app/services/create_graphs/generate_graphs.py#L1334)
- [8 kinds of graphs are generated](https://github.com/gabrielfortuny/neuroclinaical/blob/539fe9e93f962d9063f22a661f88aa67cbe4c9ff/backend/app/services/create_graphs/generate_graphs.py#L280)
- The graphs are sent to the frontent as static PNGs for display

### AI Chat

When a search query is entered in the AI Chat view:

- [The search handler sends the query to the LLM](https://github.com/gabrielfortuny/neuroclinaical/blob/539fe9e93f962d9063f22a661f88aa67cbe4c9ff/backend/app/services/data_upload/nlpRequestHandler.py#L233)
- The LLM processes the query with the context of the report in question
- The search results are sent back to the frontend

## Ollama

The Ollama hosts the gemma3:4b model which is used to extract seizure information, drug information, summary, and chat when we query with subsections of the LLM. This returns data to be post-processed before entering the database or frontend. 

- [Modelfile configures the LLM](https://github.com/gabrielfortuny/neuroclinaical/blob/main/backend/ollama/Modelfile)
- [Entrypoint script starts the model when the Ollama container starts](https://github.com/gabrielfortuny/neuroclinaical/blob/main/backend/ollama/entrypoint.sh)
