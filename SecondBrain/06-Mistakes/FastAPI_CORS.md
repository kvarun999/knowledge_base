---
tags: [mistake, api]
---
# Mistake: FastAPI CORS Headers

### Goal
Allow the Streamlit frontend to communicate with the FastAPI backend.

### Problem
Browser blocked requests due to missing Access-Control-Allow-Origin headers.

### Fix
Added CORSMiddleware to the FastAPI app instance with allow_origins=["*"].

Links: [[FastAPI_DI]], [[Dashboard]]
