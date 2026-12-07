# 🩺 DermScan AI - Skin Lesion Analysis

A dermatology assistant in the browser: you upload a photo of a skin lesion and the app asks Google's Gemini model for a structured read-out. No model runs locally, there is no training pipeline in this repo, and nothing is stored.

## 🚀 Core Features
* **Gemini analysis**: the photo goes to Gemini with an ABCDE prompt (Asymmetry, Border, Colour, Diameter, Evolving) and comes back as a benign/malignant label, a confidence score, a clinical description and 3-4 recommendations.
* **Two languages**: the whole read-out comes back in English or Arabic.
* **Structured output**: the response is validated against a JSON schema, so the label, confidence, description and ABCDE breakdown always arrive in the same shape.
* **Dashboard**: results are laid out with a confidence chart and a per-criterion breakdown.

## 🛠️ Tech Stack
* **Frontend**: React 19, TypeScript, Tailwind CSS (loaded from its CDN).
* **Intelligence**: Google Gemini through the @google/genai SDK, called with a key from `process.env.API_KEY`.
* **Charts and icons**: Recharts, lucide-react.
* **Build Tool**: Vite.

## ⚠️ Scope
Educational project, not a medical device. The label comes from a general-purpose model, not from a validated clinical classifier, so it must not be used for real diagnosis.

## 👩‍💻 Developer
**Habiba Mohamed** - AI engineer and full-stack developer.
