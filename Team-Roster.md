# Team Roster

## Christina Sheckler - Leader

I contributed to both the NLP and visualization components of our project. On the NLP side, I designed the chat system by chunking the patient's medical report and using clinical embeddings to retrieve the five most relevant chunks to the user's input query. These chunks were then fed into a small large language model (LLM), and the chunks were shown alongside the LLM's answer to the users question to reduce hallucinations and increase transparency. I also implemented code to handle ambiguities in LLM responses before sending them to the backend database. On the visualization side, I created graphs summarizing drug and seizure data, and developed a seizure electrode heatmap. To make the heatmap more interpretable, I wrote an algorithm that categorized electrodes by left, right, and center hemispheres and then grouped them by brain region to maximize visual separation. I also reviewed clinical literature on standardized language to inform my prompt engineering, ensuring the model emphasized the most relevant clinical details.


## Daanish Lateef

Primary Role was Quality Assurance for the Backend by testing the API endpoints. Documented behavior in spreadsheets to aid debugging. Additionally provided minor bugfixes to backend code. Also helped with UI/UX design and iteration on UI/UX based on usability testing feedback.

## Cole Morehouse

Most of my time has been spent working on the backend.  My most significant contributions have been to the patients, reports, users, and supplemental_materials endpoints. I was heavily involved in the planning and setup for the project, then led the QA team as the project progressed. On the QA team, I assisted in debugging almost all parts of the backend and creating the test suite.

## Gabriel Fortuny

I was involved in multiple aspects of the project, but mainly focused on software architecture and backend development. I designed the containerized backend using Docker, configuring Flask, PostgreSQL, and Ollama to support a scalable and maintainable development workflow. I also led the database schema design and API design, writing clear OpenAPI documentation to facilitate smooth coordination between subteams. In addition to implementing several API endpoints, I built the web portal frontend to provide more options to users. I regularly reviewed pull requests to maintain code quality, and my coordination across team members helped align efforts and resolve integration issues efficiently.

## Shu Zhang

I contributed primarily to the frontend development and UI/UX design of our Neuro ClinAIcal application. I implemented the user registration and sign‑in page in SwiftUI and collaborated with the backend team to integrate the SessionManager for smooth API communication.
I also supported the data visualization effort by mapping API responses to Swift Charts components, defining data models for the seizure and medication graphs, and configuring dynamic updates. Additionally, I worked with UI/UX prototyping sessions—developing wireframes, gathering usability feedback, and iterating on high‑fidelity mockups to refine navigation flow, color schemes, and accessibility. My work enhanced the frontend’s usability and overall user engagement.

## Markian Voronovych 
My focus was the backend, general SOLID Architecture enforcement, and some NLP work. My implementations were the bridge between NLP and the Flask Backend. In collaboration with Christina, I completed: AI Chat, Summarization, Drug Extraction, and Seizure extraction as well as the Upload controller logic. These were later reviewed, and some work was refactored with the help of Cole and Gabe. Additionally, I completed the login user endpoints and the token verification with Cole, before we cut token verification to provide for an easier demo flow. Outside of code, my work was focused on refining presentations, writing documentation for the Engine architecture and writing the API and Controller documentation, once again in collaboration with Gabe. The backend architecture of the entire project was designed by Gabe, Cole, and I before any code was written. I regularly overlooked documentation and implementations to enforce clean architecture principles and ensure a modular design, while keeping in mind time constraints.

## Adam Nehme

I wrote the entirety of **SessionManager**, which includes every API function needed to communicate with the backend server and retrieve the information required for the app to function. I also developed every view currently visible in the app.

The first view I created was the **SignInView**, which provides the option to sign in or use a demo mode that skips authentication and goes straight to the **MainView**.

In the **MainView**, I implemented an API call (defined in **SessionManager**) to populate the list of patients in the database. The view is dynamic—only one patient is expanded at a time—and includes options to either view or delete a patient, both of which use corresponding API calls I implemented in **SessionManager**. I also added a settings icon in the top-right corner, which opens a settings sheet containing a logout option. The sheet is built in a way that allows for the easy addition of future settings.

The final view I created is the **PatientView**, which displays all patient-specific information. At the top, it shows the patient's name along with a back button to return to the **MainView**. Below that, I built a dynamic white content box that renders based on four user-selectable options. These options are accessible via a bottom toolbar.

### Rendered Options in **PatientView**

1. **View File**  
   This is the default option rendered when the page loads. It uses API calls from **SessionManager** to check if the patient has an LTM report or any supplementary files. If such files exist, they are displayed with download and delete icons—both actions are powered by API calls I implemented. If images are embedded in the report, they are extracted and shown below the LTM report with a download option as well. If no files are present, users can upload new ones using the **DocumentPicker** view, which conforms to the iOS sandbox environment requirements.

2. **Data**  
   When this option is selected, the white box updates to show 8 graphs served from the backend. I implemented a recursive call within **SessionManager** to fetch and display graphs indexed from 0 to 8.

3. **Summary**  
   This section displays a markdown-formatted summary retrieved from the backend. It is fetched as part of the same API call used to retrieve the LTM report in the **View File** option.

4. **Ask Question**  
   This view provides a text input bar and a send button. When the user submits a question, it uses an API function I created in **SessionManager** to query the LLM model. The query is saved, and once a response is received, both the question and answer are displayed in markdown format, as returned by the model.