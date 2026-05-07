---
tags: [mistake, mlops]
---
# Mistake: Hardcoded Model Paths

### Goal
Load the latest sentiment model in worker.py.

### Problem
Script failed in Docker because it expected a local file path instead of the registry path.

### Fix
Refactored worker.py to pull models directly from the MLflow Registry URI.

Links: [[MLflow_Registry]], [[Dashboard]]
