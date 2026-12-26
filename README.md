# MedFlow (MediVault)

> **Patient-owned, sovereign medical records platform** uniting Patients, Doctors, and Caretakers with controlled QR access, privacy-preserving AI clinical extraction, and emergency medical summaries.

![MedFlow Cover](docs/cover.jpg)

> **Showcase video (1:40):** Watch the problem statement, solution, privacy-preserving AI pipeline, and app demo in [`docs/medflow_showcase.mp4`](docs/medflow_showcase.mp4).

## The Problem

Medical histories are fragmented across hospitals, labs, paper prescriptions, and chat apps. Patients lose track of past reports, emergency responders miss critical allergies or medications, and uploading raw clinical PDFs directly to cloud AI risks exposing sensitive personal identity data.

## The Solution

**MedFlow (`MInd_check`)** gives patients sovereign control in one calm, daylight cross-platform app:

- **Three connected portals** — dedicated Patient Vault, Doctor Console, and Caretaker View sharing consent-based records.
- **One-time QR access & emergency summary** — instant access to verified records, blood group, allergies, and active medications when seconds count.
- **Privacy-preserving AI extraction** — personal identifiers (name, phone, email, MRN/Aadhaar, DOB, address) are masked **locally** before de-identified clinical text is sent to Groq AI (`openai/gpt-oss-120b`), then re-attached client-side.
- **AI Consultation Assistant** — live Groq Whisper (`whisper-large-v3-turbo`) speech-to-text in transient memory, clinical suggestions with allergy warnings, doctor-specific preferred medicine memory, and printable PDF prescriptions.

## What's inside

- **Cross-Platform App (Expo / React Native + Web)** — landing page, role selection, onboarding, Patient, Doctor, Caretaker, and Emergency Summary views.
- **Interactive Web Prototypes** — open [`index.html`](./index.html), [`patient-dashboard.html`](./patient-dashboard.html), or [`doctor-dashboard.html`](./doctor-dashboard.html) directly in a browser.
- **Clinical Document Extractor (`extractor/`)** — FastAPI Python service supporting PDF, DOCX, TXT, and image ingestion with offline verification tests.
- **Resilient AI Key Pool** — automatic 4-key rotation (`EXPO_PUBLIC_GROK_API_KEY_1..4`) with 60s cooldown on HTTP 429/503.
- **Supabase Backend** — real auth, vault storage, QR patient linking, and doctor preferred medicine tracking (`supabase_schema.sql`).

## Built with

- **Mobile & Web:** Expo 58 · React Native 0.88 · React 19 · React Native Web
- **Backend & Storage:** Supabase · AsyncStorage · FastAPI (`extractor/`)
- **AI & Voice:** Groq (`openai/gpt-oss-120b` + `whisper-large-v3-turbo`) · Gemini extractor option
- **Documents & QR:** `expo-print` · `expo-sharing` · `expo-camera` · `react-native-qrcode-svg`

## Run it on your computer

```bash
git clone https://github.com/Melroy25/MInd_check.git
cd MInd_check
npm install
npx expo start
```

Press **`w`** for web, **`a`** for Android, **`i`** for iOS, or scan the QR code in Expo Go.

Build the web bundle:

```bash
npm run build
```

Run the optional Python extractor service:

```bash
npm run extractor
```

### Environment variables

Copy `.env.example` to `.env.local` and configure:

- `EXPO_PUBLIC_SUPABASE_URL` & `EXPO_PUBLIC_SUPABASE_ANON_KEY`
- `EXPO_PUBLIC_GROK_API_KEY_1` (optional `_2.._4` for automatic failover)
- Optional `EXPO_PUBLIC_GROK_MODEL` (defaults to `openai/gpt-oss-120b`)

## Project layout

```text
docs/
  cover.jpg                  # 16:9 Swiss-daylight bento cover artwork
  medflow_showcase.mp4       # 1-2 min problem, solution & demo video
assets/                      # Brand mark & role illustrations
components/                  # Patient, Doctor, Caretaker portals & AI modals
services/                    # Privacy anonymizer, Groq/Gemini clients, Supabase, PDF
src/                         # Onboarding & Emergency Summary screens
extractor/                   # Python FastAPI clinical document extractor
tests/                       # Node unit tests for AI failover & auth
```

## License

Built by [Melroy Luvis Almeida](https://github.com/Melroy25) & team. See [`LICENSE`](./LICENSE).
