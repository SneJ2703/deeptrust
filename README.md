# DeepTrust

# DeepTrust - Multimodal Content Authenticity Platform

[cite_start]DeepTrust is an intelligent, real-time content authenticity platform engineered to detect fake and manipulated media across four distinct modalities: text, images, audio, and video[cite: 2]. [cite_start]By integrating state-of-the-art machine learning models into a unified web application, it addresses the critical threat that sophisticated synthetic media poses to information integrity[cite: 3, 4].

[cite_start]The platform is uniquely optimized for South Asian digital media ecosystems, featuring native support for code-mixed languages and achieving an approximate accuracy of **89.7%** on multilingual text classification tasks[cite: 5, 159].

---

## 🚀 Key Features

* [cite_start]**Multimodal Detection:** Independent pipelines to flag anomalies in Text, Images, Audio, and Video files[cite: 33, 56].
* [cite_start]**Regional & Multilingual Focus:** Native support for English, Hindi, Bengali, and Banglish (Bengali written in the Roman script)[cite: 5, 108].
* [cite_start]**Robust Text Classification:** Fine-tuned cross-lingual transformer architecture trained specifically on South Asian misinformation patterns (e.g., viral WhatsApp forwards, conspiracy language)[cite: 61, 70, 97].
* [cite_start]**Deepfake Analysis:** Artifact detection for GAN-generated images, synthetic voice/cloning audio, and spatial/temporal inconsistencies in video tracks[cite: 79, 82, 85].
* [cite_start]**Developer Ready:** Fully exposed REST API built with FastAPI for swift third-party integration[cite: 30, 37].

---

## 🏗️ System Architecture & Tech Stack

[cite_start]DeepTrust follows a modern, decoupled client-server architecture built to scale independently[cite: 40].

### The Technology Stack
* [cite_start]**Frontend:** React + Vite (TypeScript) using Tailwind CSS for a utility-first, responsive interface[cite: 42, 54].
* [cite_start]**Backend:** FastAPI (Python 3.11) powered by an ASGI server using Uvicorn[cite: 42, 54].
* [cite_start]**Machine Learning Pipelines:** * **Text Modality:** Fine-tuned `xlm-roberta-base` via PyTorch[cite: 54, 101].
  * [cite_start]**Audiovisual Modalities:** HuggingFace Inference API + local pipelines[cite: 4, 54].
  * [cite_start]**Audio Processing:** Librosa for waveform and spectral feature extraction (MFCCs)[cite: 54, 82].

### Project Directory Structure
```text
DeepTrust/
├── backend/               # FastAPI server — routes, models, inference logic [cite: 52]
│   └── app/
│       ├── main.py        # Application entry point & CORS configuration [cite: 52]
│       ├── models/        # Model loading and inference helper functions [cite: 52]
│       └── routers/       # Individual routers for text/image/audio/video [cite: 52]
├── frontend/              # React + Vite TypeScript SPA [cite: 52]
│   └── src/
│       ├── components/    # Reusable UI elements (UploadBox, ResultCard) [cite: 52]
│       └── pages/         # Page-level views for each modality [cite: 52]
└── TEXT_DETECTOR.md       # Detailed documentation for the NLP module [cite: 52]

## Backend
FastAPI server powered by HuggingFace inference API and local pipelines.
🪟 Windows
```bash
cd backend
python -m venv venv ( py -3.11 -m venv venv)
venv\Scripts\Activate
pip install -r requirements.txt
pip install transformers torch librosa
copy .env.example .env
uvicorn app.main:app --reload --port 8000
```
🍎 macOS / 🐧 Linux
```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

## Frontend
React + Vite application built with Tailwind CSS.

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```
