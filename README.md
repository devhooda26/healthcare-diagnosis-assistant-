# AI-Powered Healthcare Diagnosis Assistant (final build)
Glassmorphism UI (dark/light toggle, 3D lungs), X-ray analysis (ResNet-18 + Grad-CAM), RAG health chat, multi-page navigation.

## Run (one command serves API + UI)
```bash
cd backend
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```
Open http://localhost:8000 · API docs: http://localhost:8000/docs

## Train the model
Mac/Linux: `pip install kagglehub && python download_data.py && python train.py --data-dir data/chest_xray --quick` (drop `--quick` for the full run).

Use `backend/train_colab.ipynb` on Colab (T4 GPU), or locally: `python train.py --data-dir <path>/chest_xray`.
Copy `xray_model.pt` + `metrics.json` into `backend/weights/` and restart: the app switches from **demo** to **trained** mode and shows real metrics on "How It Works".

## Optional LLM
Copy `backend/.env.example` to `.env` and set `OPENAI_API_KEY`. Without it, chat uses a grounded mock reply.

Educational project, not a medical device.
# healthcare-diagnosis-assistant-
