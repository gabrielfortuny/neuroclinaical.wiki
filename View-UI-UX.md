![](https://keep.google.com/u/1/media/v2/1SBFUp-BnH1PxDGq5kMciUM4x10JoFxsQ2spFscnFmx2ghoueiz8DQQfyxzIYo2aP/1uZ6vYgcVAYfMh26oVZvEa_x4CsoQiSDHHFzBd2Lf5oUFIO-fDM4gQuOpZGNCBg?sz=512&accept=image%2Fgif%2Cimage%2Fjpeg%2Cimage%2Fjpg%2Cimage%2Fpng%2Cimage%2Fwebp)
## UI/UX Documentation for NeuroClinAIcal

### UI/UX Flow Map
The user interface of NeuroClinAIcal is designed to facilitate intuitive navigation through patient data and support clinical analysis powered by AI. The typical user journey starts at the Dashboard, a central hub where all patient profiles are listed. From here, users can seamlessly access detailed patient views. These detail pages include functionalities such as uploading clinical reports, browsing visualizations, and interacting with AI modules to derive insights.

---

### Dashboard View
The dashboard, implemented in [dashboard.py](https://github.com/gabrielfortuny/neuroclinaical/blob/main/frontend/web/app/routes/dashboard.py), serves as the main entry point for interacting with patient records. It provides a concise and clickable list of patients. Initially, the UI featured a "+" icon on the dropdown menu, which many users mistakenly interpreted as a function to add a new patient. To address this issue, the icon was replaced with a downward arrow, which better signifies a dropdown. Additionally, a clearly marked "+" icon was added to the Add Patient button to eliminate ambiguity. These changes emerged directly from usability testing that indicated confusion over iconography and interaction flow.

---

### Patient Detail View
Patient detail pages are managed through [patients.py](https://github.com/gabrielfortuny/neuroclinaical/blob/main/frontend/web/app/routes/patients.py). These views allow users to access individual patient records, where they can upload clinical PDFs, examine supplemental data, view visualizations, and interact with AI tools for deeper analysis. The interface design aims to keep all relevant tasks within a single page to reduce context switching and streamline user workflows. However, user testing revealed several usability issues. The button for uploading PDFs lacked clarity, leading to failed attempts at importing data. Additionally, the "Search" button, which was meant to initiate AI analysis, was often misunderstood. Some dropdown items opened new pages while others performed single actions, creating an inconsistent user experience.

To resolve these problems, the team renamed the "View Raw Data" button to "View Files," which better reflected the action users were expected to take. The AI-related interaction button was changed from "Search" to "Ask AI," making its purpose immediately understandable. Dropdown menu behavior was standardized so all actions now follow predictable interaction patterns. Navigation between patient profiles was also refined, ensuring that users no longer needed to minimize their current view to access another patient’s data.

---

### Data Visualization and Toggle Interface
This section of the UI, offers multiple layers of interactive visualizations. The seizure graph is enhanced with toggles that allow users to overlay additional data, such as seizure onset zone (SOZ) information and drug treatment correlations. Users can activate these toggles individually or in combination to gain multifaceted insights into patient data. Visual cues, such as highlights, indicate which data layers are active.

The addition of a heatmap overlay and seizure duration visuals was based on clinician feedback, which emphasized the need for more granular and customizable views. These enhancements provide richer, context-sensitive data interpretation while maintaining a clean and intuitive interface.

---

### Usability Testing Summary
User feedback was instrumental in shaping the current design. Qualitatively, users expressed difficulty distinguishing between dropdown menu actions and were confused by ambiguous button labels such as "Search." The process for uploading PDF files was not intuitive, and the use of similar icons for distinct actions added to the confusion. These issues led to meaningful changes in both layout and labeling across the application.

Quantitative testing yielded mixed results. While tasks like finding a patient summary had a perfect success rate, only 71% of users were able to add a patient with one click, and none were able to import a PDF within the expected number of clicks. The "Ask AI" functionality, previously labeled "Search," saw a success rate of just 57%. In contrast, the visualization discovery rate was relatively high at 86%.

| Task                      | Target Metric     | Success Rate |
|---------------------------|-------------------|--------------|
| Add Patient               | 1 click           | 71%          |
| Import PDF               | <= 3 clicks       | 0%           |
| Find Visualization       | <= 4 clicks       | 86%          |
| Ask AI a Question        | 1 click           | 57%          |
| Find Patient Summary     | <= 3 clicks       | 100%         |


---

### Appendix
A full demo of the UI and UX flow, including all updated visual features, is available here: [https://youtu.be/ckUBLgcmzuc](https://youtu.be/ckUBLgcmzuc). The evolution of the interface reflects extensive testing and refinement aimed at optimizing user performance and minimizing friction. Every major change was grounded in observed behavior, ensuring that improvements aligned with user expectations and clinical workflow efficiency.
