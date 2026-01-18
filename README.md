# genai-baseline

[![CI](https://github.com/your-username/genai-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/your-username/genai-baseline/actions/workflows/ci.yml)

---

## Module 0 — Environment, Tooling, and Governance Onboarding
  
**Modality:** Blended (self‑paced + live session)

**Purpose:**  
This module sets up the foundational environment for the rest of the program. We establish a standard project folder, code formatting, testing, and a minimal Python API server.

---

## Mini-Glossary

- **API server:** A small web service that receives requests and returns responses. We use [FastAPI](https://fastapi.tiangolo.com/), a popular Python package.  
- **Repository (repo):** Your project folder tracked by Git. It contains code, configuration, and documentation.  
- **CI (Continuous Integration):** Automated checks that run when you push code, so mistakes are caught early.

---

## Quick Links to Online Resources

- [Hugging Face LLM Course](https://huggingface.co/course/chapter1) (Intro chapters)  
- [DeepLearning.AI — Generative AI with LLMs](https://www.deeplearning.ai/short-courses/generative-ai-with-llms/) (Overview)

---

## Hands-On Lab — Step by Step

1. **Create a new Git repository**  
   ```bash
   git init

2. **Create and activate a Python virtual environment**
   ```bash
   py -m venv venv
   venv\Scripts\Activate   # Windows PowerShell
   
3. **Install FastAPI and Uvicorn**
   ```bash
   pip install fastapi uvicorn
4. **Create a simple FastAPI app (app/main.py) with a /health endpoint**
   ```bash
   from fastapi import FastAPI

   app = FastAPI()

   @app.get("/health")
   def health():
       return {"status": "ok"}
   ```
   
   **Run the app locally:**
   ```bash
   uvicorn app.main:app --reload --port 8080

5. **Add a basic test (tests/test_health.py) using pytest:**
   ```bash
   from fastapi.testclient import TestClient
   from app.main import app

   client = TestClient(app)

   def test_health_endpoint():
       response = client.get("/health")
       assert response.status_code == 200
       assert response.json() == {"status": "ok"}
   ```
   **Run test locally:**
   ```bash
   pytest

  6. **Set up CI workflow (.github/workflows/ci.yml) to run tests automatically on each push.**



