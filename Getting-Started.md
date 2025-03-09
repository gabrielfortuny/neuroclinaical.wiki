# Getting Started

## Direct Dependencies

### Front-end Dependencies

- [IronPDF](https://ironpdf.com/python/): Extracts images and text from any PDFs uploaded.
- [Docx2txt](https://pypi.org/project/docx2txt/): Extracts images and text from any Docx files uploaded.
- [PythonKit](https://github.com/pvieito/PythonKit): Allows running of Python Scripts in Swift.

### Back-end Dependencies

- [DeepSeek-r1](https://ollama.com/library/deepseek-r1): Processes all LLM data.
- [Flask](https://flask.palletsprojects.com/en/stable/): Sets up internal endpoints for communication.
- [HuggingFace Transformer](https://huggingface.co/docs/transformers/en/index): Provides additional training for DeepSeek.

## Build and Run

### Prerequisites

- [Docker](https://www.docker.com/)
- [Visual Studio Code](https://code.visualstudio.com/) with [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension (recommended)

### Developing in the Dev Container

1. Clone the repository.

   ```bash
   git clone git@github.com:gabrielfortuny/neuroclinaical.git
   ```

2. Open the repository in Visual Studio Code.

   ```bash
   code neuroclinaical
   ```

3. Reopen the repository in the dev container when prompted, or click the remote window button in the bottom left corner and select "Reopen in Container".
