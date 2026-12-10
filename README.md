# MediScan

**Multilingual Medical Report Explainer** with report-driven 3D anatomical visualization, voice narration, and visual Indian Sign Language (ISL) support.

> **Medical Safety Notice:** MediScan extracts laboratory and imaging values and translates medical terminology into plain language. It does **not** diagnose, predict, or prescribe treatment. Always consult a qualified clinician.

---

## Features

- **Document & Text Ingestion**
  - Upload medical lab reports, imaging summaries, or echocardiography reports (`.pdf`, `.jpg`, `.png`, `.webp`, `.heic`) or enter structured/raw text directly.
  - Parses scalar values, reference ranges, and compound dimensions (e.g., `18.0 x 12.0 mm` thrombus measurements).
- **Deterministic Range Evaluation & Guardrails**
  - Evaluates extracted biomarkers deterministically against stated reference ranges (`NORMAL`, `LOW`, `HIGH`, `ABNORMAL`) with verification checks and PHI log sanitization.
- **Report-Driven 3D Organ Inspector**
  - Dynamically renders only the organs relevant to biomarkers found in the report using **Three.js**, **@react-three/fiber**, and **@react-three/drei**, with a 2D SVG fallback (`BodyMap2DFallback.tsx`) if WebGL is unavailable.
  - Includes an interactive **4-Chamber Cutaway 3D Heart Model** highlighting structures such as the left atrium, LA appendage clot/thrombus, mitral valve regurgitation, left ventricle, and pulmonary artery, alongside liver, lungs, kidneys, pancreas, thyroid, and bloodstream views.
  - Spaced clickable 3D hotspot pins open a single glassmorphic Inspector HUD and trigger voice readout.
- **Multilingual UI & Voice Readout**
  - Full UI localization (`i18next`) and speech narration across **English (`en`)**, **Hindi (`hi`)**, and **Tamil (`ta`)**.
- **Visual Sign Language (ISL) Player**
  - HTML5 `<video>` stream player (`SignVideoPlayer.tsx`) with animated medical sign sequences and synchronized captions.
- **FHIR Export & Medical Glossary RAG**
  - Exports structured findings in FHIR format (`/api/reports/{report_id}/fhir`) and retrieves plain-language definitions from the medical knowledge base.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS, Framer Motion, Lucide React, i18next, Firebase |
| **3D Visualization** | Three.js, `@react-three/fiber`, `@react-three/drei` |
| **Backend** | Python, FastAPI, Uvicorn, Pydantic |
| **Parsing & AI** | `pdfplumber`, `pypdf`, Pillow, Google GenAI (`google-genai`), ChromaDB, `fhir.resources` |
| **Testing** | Pytest |

---

## Project Structure

```text
.
├── backend/
│   ├── core/                 # Configuration and PHI log sanitization
│   ├── data/knowledge_base/  # Medical glossary JSON
│   ├── prompts/              # Prompt templates (classification, extraction, explanation, guardrails)
│   ├── schemas/              # Pydantic models for classification, extraction, evaluation
│   ├── services/             # OCR, extraction, deterministic eval, verification, RAG, FHIR
│   ├── main.py               # FastAPI application entrypoint
│   └── requirements.txt
├── firebase/                 # Firestore rules, indexes, and Storage rules
├── frontend/
│   ├── public/models/        # 3D assets (liver.glb, lungs.glb)
│   └── src/
│       ├── components/       # 3D organ inspector, ISL video player, voice mode, inputs, layout
│       ├── i18n/             # English, Hindi, and Tamil translations
│       ├── pages/            # Home, Privacy & Consent, Responsible AI pages
│       ├── services/         # API client and Firebase integration
│       └── utils/            # Organ mapper and multilingual speech engine
├── tests/backend/            # Pytest test suite and verification scripts
├── .env.example
└── .gitignore
```

---

## Getting Started

### Prerequisites

- **Python** 3.10+
- **Node.js** 18+ and **npm**

### 1. Environment Setup

Copy `.env.example` to `.env` and fill in your credentials as needed:

```bash
cp .env.example .env
```

Key environment variables in `.env.example`:
- `BACKEND_PORT` (default `8000`)
- `BACKEND_HOST` (default `127.0.0.1`)
- `GEMINI_API_KEY` (optional, for LLM-assisted extraction/explanation)
- `GOOGLE_APPLICATION_CREDENTIALS` (path to Firebase `service_account.json`, if using Firestore)
- `VITE_API_BASE_URL` (default `http://localhost:8000`)
- `VITE_FIREBASE_*` (optional Firebase client config)

### 2. Run the Backend (FastAPI)

```bash
cd backend
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS / Linux:
# source venv/bin/activate

pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

API health check: `GET http://localhost:8000/health`

### 3. Run the Frontend (React + Vite)

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

### 4. Build & Test

**Frontend type-check & production build:**
```bash
cd frontend
npm run build
```

**Backend tests:**
```bash
pytest tests/backend
```

---

## API Endpoints

- `GET /health` — Backend, Gemini, and Firestore status check
- `POST /api/process-document` — Upload and analyze a PDF/image medical report
- `POST /api/process-structured-input` — Analyze structured lab/echo entries
- `POST /api/process-raw-text` — Analyze pasted raw report text
- `POST /api/purge-user-data` — Delete stored user report data
- `GET /api/reports/{report_id}/fhir` — Export report findings as FHIR resources
