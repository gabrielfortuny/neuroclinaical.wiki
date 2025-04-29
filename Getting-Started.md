# Getting Started

Our project is fully containerized using Docker. Docker ensures that all dependencies are handled seamlessly, making the setup process straightforward.

## Prerequisites

Before getting started, ensure you have the following installed on your system:

- [Git](https://git-scm.com/)
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/install/) (comes bundled with Docker Desktop)

## Setting Up the Project

### Clone the Repository

Start by cloning the Neuroclinical repository to your local machine:

```bash
git clone https://github.com/gabrielfortuny/neuroclinaical.git
cd neuroclinaical
```

### Download Custom Fine-Tuned Models

Download GGUF files at: [seizures.gguf](https://drive.google.com/file/d/1G8UKWh588-QmP_-udfSi_0SZjZiUQxZ0/view?usp=drive_link) and [drug.gguf](https://drive.google.com/file/d/1h7GoePkwvmrt-FPZb-FTYYEVa1HzHtWI/view?usp=drive_link)

Drop both of these GGUF files in the project in the directory `neuroclinaical\backend\ollama\models`.

### Start the Docker Containers

The project uses Docker Compose to manage multiple services. When you start the containers, the following services will be launched:

- Flask Backend: The core backend handling API requests.
  - All Python dependencies in `backend/requirements.txt` are automatically installed.
- PostgreSQL Database: The database for storing all data.
- Ollama Instance: Runs LLMs.
  - Automatically pulls required LLMs as described in `backend/ollama/Modelfile`.
- Flask Web Frontend: A supplementary web interface for managing patients and documents outside of the iOS app.
  - Also automatically installs dependencies in `frontend/web/requirements.txt`.

To start the containers, simply run:

```bash
docker-compose build
docker-compose up
```

This command will build the Docker images (if not already built) and launch the containers.

### Access the Application

Once the containers are running:

- The backend API will be available at http://localhost:8000/.
- The web frontend can be accessed in your browser at http://localhost:8001/.
- PostgreSQL and Ollama are only accessible to the backend Flask container on a private network.

### Stopping the Containers

To stop the running containers, use:

```bash
docker-compose down
```

This will gracefully shut down all the services.

## Notes

- Make sure Docker is running on your system before starting the containers.
- If you encounter any issues during setup, check the logs in Docker Desktop or by running:

```bash
docker-compose logs
```
