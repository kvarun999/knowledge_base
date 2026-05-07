# AI-Powered Personal Knowledge Base

This repository contains a local, privacy-first Personal Knowledge Management (PKM) system utilizing Obsidian, Ollama, and local Large Language Models (LLMs). It implements a Retrieval-Augmented Generation (RAG) architecture entirely on the local machine.

## Repository Structure
- `/SecondBrain`: The Obsidian Vault containing all Markdown notes, structured by category, with bi-directional links and Dataview dashboards.
- `/deliverables`: Contains the mandatory AI interaction logs and the project reflection.
- `docker-compose.yml`: Infrastructure configuration to run the Ollama REST API and pull required models.
- `.env.example`: Environment variable documentation.

## Prerequisites
- Docker and Docker Compose
- Obsidian Desktop App

## How to Run the Project

1. **Start the AI Backend:**
   Navigate to the repository root and start the Ollama service:
   `docker-compose up -d`
   *Note: On the first run, the container will take several minutes to download the models. You can monitor progress with `docker logs -f ollama-pkm`.*

2. **Verify the API:**
   Ensure the service is healthy by running:
   `curl http://localhost:11434`
   You should receive the message: `Ollama is running`.

3. **Open the Frontend:**
   - Launch Obsidian.
   - Select **"Open folder as vault"** and choose the `SecondBrain` directory.
   - The Smart Connections plugin is pre-configured to connect to `localhost:11434`.
   - Open the command palette (`Ctrl+P`) and run `Smart Connections: Force re-index` to build the local vector embeddings.

## Observations
Running inference locally shifts the bottleneck from network latency to local compute, but ensures absolute data sovereignty. By enforcing a strict structural format on notes (especially the Mistake logs), the LLM is able to extract highly contextual patterns that a generalized, cloud-based model would miss.