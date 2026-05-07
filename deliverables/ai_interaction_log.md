# AI Interaction Log

## 1. Summarise my understanding of Distributed Sentiment Platform based on my notes
**Prompt:** "Summarise my understanding of the Distributed Sentiment Platform based on my notes"
**AI Response:** Based on your notes, the Distributed Sentiment Platform is a 6-service architecture you built. It utilizes MLflow for centralized model management (acting as the single source of truth) and relies on Redis Streams as an append-only data structure for message brokering and streaming between services. You also recently refactored the worker script to pull models directly from the MLflow Registry URI rather than relying on hardcoded local paths.

## 2. What are the most common mistakes I have made and what patterns do you see?
**Prompt:** "What are the most common mistakes I have made and what patterns do you see?"
**AI Response:** Analyzing your `06-Mistakes` folder, a clear pattern emerges around infrastructure configuration and backend connectivity. You encountered a Docker socket permission error (fixed via user groups), a FastAPI CORS blockage (fixed via CORSMiddleware), a Redis connection exhaustion issue (fixed by implementing a global connection pool via dependency injection), and a local file path error in Docker (fixed by utilizing the MLflow registry). The underlying theme is transitioning from local development scripts to robust, distributed deployments.

## 3. Which concepts in my vault are connected but I have not explicitly linked yet?
**Prompt:** "Which concepts in my vault are connected but I have not explicitly linked yet?"
**AI Response:** You have a note on `Docker_Best_Practices` that discusses keeping image sizes minimal, and a note on `Go_vs_Cpp` discussing Go's concurrency. Because Go compiles to a single static binary, it is highly relevant to minimal Docker multi-stage builds. You should consider linking `Go_vs_Cpp` to `Docker_Best_Practices`.

## 4. Generate 5 revision questions based on my DSA notes
**Prompt:** "Generate 5 revision questions based on my DSA notes"
**AI Response:** 1. What is the time complexity of Binary Search, and what prerequisite must the data meet?
2. Explain the difference between Go's concurrency model (goroutines) and C++'s approach.
3. How does Dependency Injection in FastAPI improve testing and modularity?
4. What is posterior collapse in a Variational Autoencoder, and how can KL annealing mitigate it?
5. What are the advantages of using Redis Streams over traditional pub/sub for message brokering?

## 5. What topic should I study next based on the gaps in my notes?
**Prompt:** "What topic should I study next based on the gaps in my notes?"
**AI Response:** You have strong foundational notes on model training (PPO, VAEs) and deployment infrastructure (Docker, MLflow, Redis). However, you lack notes on data validation, observability, and monitoring (e.g., Prometheus, Grafana, or Evidently AI). Given your interest in MLOps and distributed platforms, studying observability would bridge the gap between deploying your models and maintaining them in production.
