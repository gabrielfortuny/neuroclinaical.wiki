# **APIs and Controller**

## API

The application interacts with a backend server hosting a Large Language Model (LLM) via API calls to a backend that makes requests to the LLM (locally hosted on a separate port). The primary APIs include:

1. **LLM API (Restricted to calls from Primary Backend API)**
    - **Endpoint**: `GET /api/generate`
    - **Input**: Take a query with information for analysis attached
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

## **Backend Controllers**

Controllers in the app handle user interactions, API requests, and data storage. The key controllers include:

1. **[UploadController](https://github.com/gabrielfortuny/neuroclinaical/blob/main/backend/app/services/data_upload/uploadHandlers.py)**
    - **Description:** Handles document upload, text extraction, and local storage of reports.
    - **Functionality Breakdown:** Receives an instantiated but unpopulated report object as well as the file path to what it is responsible for analyzing. Extracts text and images from a file at the given file path, uses this text to generate a summary, and stores it. Stores images it has extracted locally for further usage. Uses previously extracted text and breaks it into days, feeds those days into analysis to record and store seizures and drug administration in order to create a report instance in persistent memory.
    - **Structure Breakdown:** Ignores the content type when called and modularly calls the correct functor to extract data for that particular content type. Currently supports Docx and PDF.


2. **[SendRequestToModel](https://github.com/gabrielfortuny/neuroclinaical/blob/main/backend/app/services/data_upload/nlpRequestHandler.py)**
    - **Description:** Handles sending extracted text to the LLM and receiving data in any format.
    - **Functionality Breakdown:** Receives a request to be sent and ensures it is received by the LLM. Returns just the response, abstracting away unnecessary metadata.
    - **Structure Breakdown:** Ignores the type of request it is receiving to be sent and allows modularity in how we handle calls to Ollama and if we ever wanted to switch it out to be hosted non-locally or to a model not supported by Ollama through its local hosting capabilities. 


3. **[MakePlot2](https://github.com/gabrielfortuny/neuroclinaical/blob/main/backend/app/services/create_graphs/create_graphs.py)**
    - **Description:** Handles creation of graphs 
    - **Functionality Breakdown:** Takes existing data for a patient from the database and turns it into up to 8 different graphs. 
    - **Structure Breakdown:** Allows for modularity in our graph creation; Changes to existing graphs or increasing the number of graphs offered only requires extensions of this function to be supported.

## **Front End API Usage**

0. **User Endpoints**

While these are both complete and functional, they are not utilized by our demo and therefore outside the scope of this overview. They are responsible for assigining and setting keys for access while registering, logging in, and changing user credentials.

1. **Reports Endpoints**

We utilize the reports endpoints to allow users to upload data for patients through a post request directly to "/reports/" using a JSON containing the patient ID and the file. This returns to us the new report ID for us to use in the future and a message telling us the report was successfully uploaded. We use get requests to "/reports/<report_id>" to later get summary information for the report once the user clicks on the summary display. We utilize "reports/<int:report_id>/image_ids" to get all the ids of the images that were extracted from the report, which we later display inline by doing individual queries to grab those images using "reports/<int:image_id>/image". We allow the user to redownload the report they uploaded using "reports/<int:report_id>/download".

2. **Supplemental Materials Endpoints**

We utilize "/supplemental_materials" to upload any data that isn't meant to be analyzed but mean to be easily accessible. This returns as an ID we can use to redownload it through "/supplemental_materials/<int:id>/download".

3. **Patients Endpoints**

We utilize the patient endpoints for creating patients through post requests to "/patients/". For fetching all patients and patient-related data we use a get request to "/patients/" and a get request to "/patients/<int:patient_id>", respectively, where we are returned patient IDs and patient name information. To get the reports associated with a patient we use "patients/<int:patient_id>/reports" to acquire the report IDs, which we can use to fetch individual reports to display to the user. This allows us to get report summaries. We use a similar endpoint "patients/<int:patient_id>/supplemental_materials" to get the IDs of supplemental materials for further fetching. Finally, to fetch the graphs we need for to display for the user in their data view, we access "patients/<int:patient_id>/graph/<int:graph_number>", where graph number is a known variation of the 8 possible graphs we could possible output.

4. **Chat Endpoints**

There is only one chat endpoint, and it is used for sending queries we want analyzed in reference to a report, this endpoint is "chat/<int:report_id>/messages" where we provide a JSON holding a query and receive a JSON with our response under the key "message". This is used when the user enters a search query and awaits a response.

