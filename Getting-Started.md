# Getting Started

## Direct Dependencies

### Front-end Dependencies

- [Alamofire](https://github.com/Alamofire/Alamofire): helps with networking, especially with images.

### Back-end Dependencies

- See our [requirements.txt](https://github.com/gabrielfortuny/neuroclinaical/blob/main/backend/requirements.txt). These will be installed automatically with Docker.

## Build and Run

### Prerequisites

- [Docker](https://www.docker.com/)
- [Visual Studio Code](https://code.visualstudio.com/) with [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension (recommended)

### Backend

#### Developing in the Dev Container

1. Clone the repository.

   ```bash
   git clone git@github.com:gabrielfortuny/neuroclinaical.git
   ```

2. Open the repository in Visual Studio Code.

   ```bash
   docker-compose build
   docker-compose up
   ```

### Frontend

#### Clone the repo and open in XCode.