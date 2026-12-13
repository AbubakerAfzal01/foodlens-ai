<div align="center">

<img src="frontend/assets/foodlens-logo.png" alt="FoodLens AI Logo" width="145">

# FoodLens AI

### Scan. Analyze. Stay Informed.

**Understand what's inside your food before you buy it.**

Scan food ingredient labels, check dietary compatibility, identify potential allergens, and understand every ingredient with AI-assisted explanations.

[![Live Demo](https://img.shields.io/badge/Explore%20Live%20Demo-16a34a?style=for-the-badge)](https://foodlens-ai-lemon.vercel.app)
[![Demo Video](https://img.shields.io/badge/Watch%20Demo-YouTube-red?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/a3OglqeQiFo)

<br>

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-000000?logo=flask&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-AI-4285F4?logo=googlegemini&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Deployment-Vercel-000000?logo=vercel&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-42%20Passing-2ea44f)
![Devpost](https://img.shields.io/badge/Global%20AI%20Builder's%20Challenge-2026-003E54)

<br>

[Features](#-features) · [How It Works](#-how-it-works) · [Tech Stack](#-technology-stack) · [Installation](#-getting-started) · [API](#-api-reference) · [Testing](#-testing) · [Team](#-team)

</div>

---

## Overview

Reading food labels shouldn't be complicated.

People following religious, ethical, or dietary restrictions often have to examine ingredient lists carefully. Small print, unfamiliar languages, and ambiguous ingredient names make this process even harder.

Ingredients such as gelatin, glycerin, E471, and mono- and diglycerides may have different sources that aren't identified on the packaging.

**FoodLens AI helps simplify this process.**

It combines AI-powered label recognition with a transparent ingredient rule engine to help users understand what's in their food.

Instead of simply returning a Yes or No, FoodLens explains individual ingredient results and highlights potential concerns.

## Demo Video

☞ Watch the demo: https://youtu.be/a3OglqeQiFo

☞ Devpost project: https://devpost.com/software/foodlens-ai-8pt0oe

## ✨ Features

| Feature | Description |
|---|---|
| 📷 **Smart Label Scanning** | Capture or upload food ingredient labels in different languages using AI vision. |
| ✍️ **Manual Ingredient Input** | Paste an ingredient list directly when scanning isn't convenient. |
| 🥗 **Five Dietary Profiles** | Check compatibility with Halal, Vegetarian, Vegan, Hindu-friendly, and Kosher profiles. |
| 🥜 **Allergen Detection** | Identify 14 allergen groups and highlight allergens selected by the user. |
| 🔍 **Ingredient Analysis** | Get individual OK, Doubtful, Not OK, or Unknown verdicts with explanations. |
| ⚠️ **Precautionary Alerts** | Handle separate statements such as "May contain" and shared-equipment warnings. |
| 📊 **Nutrition Information** | Display calories, protein, carbohydrates, fats, and other available nutrition information with its original serving basis. |
| 🤖 **AI-Assisted Verification** | Use Gemini and Google Search grounding to estimate unresolved ingredient sources, with confidence levels and source links. |
| 🔒 **Privacy-Focused Experience** | No account required. Recent checks remain on the user's device. |

### Understanding Ingredient Verdicts

FoodLens uses four verdict categories:

| Verdict | Meaning |
|---|---|
| ✅ **OK** | No conflict identified with the selected dietary profile. |
| 🟡 **Doubtful** | Compatibility depends on the ingredient's source or processing. |
| ⛔ **Not OK** | A conflict with the selected dietary profile was identified. |
| ❔ **Unknown** | No applicable rule is available. This is never treated as OK. |

The overall result follows the strictest ingredient verdict.

---
## System Architecture

FoodLens AI follows a hybrid architecture combining deterministic ingredient rules with AI-assisted recognition and estimation.
![How FoodLens AI Works](frontend/assets/foodlens-architecture.gif)
### Processing Pipeline

**1. Input Processing**

The application accepts a food label image or manually entered ingredient text.

**2. AI-Based Recognition**

For image uploads, Gemini Vision extracts structured information, including ingredients, precautionary statements, and available nutrition details.

**3. Deterministic Ingredient Analysis**

The backend evaluates recognized ingredients against `backend/data/ingredients.json`, containing 525 ingredient rules, E-number aliases, and allergen keywords.

Known conflicts are handled by the rule engine and cannot be overridden by AI estimates.

**4. AI-Assisted Estimation**

Gemini with Google Search grounding assists with unresolved ingredients. Estimates include confidence information and supporting source links.

Low-confidence or unsuccessful estimates preserve the original classification and provide a warning.

**5. Result Generation**

The application returns ingredient classifications, overall dietary compatibility, allergen alerts, precautionary warnings, and available nutritional information.

### AI Integration and Validation

AI is used as an analysis assistant, not as the sole decision-making authority.

| Component | Responsibility |
|---|---|
| Gemini Vision | Extract structured information from food label images. |
| Ingredient Rule Engine | Classify known ingredients using predefined rules. |
| Gemini + Google Search | Assist with unresolved ingredient sources. |
| Backend Validation | Validate AI responses and enforce application rules. |
| Frontend | Present analysis results and explanations. |

Additional safeguards include:

- Treating package text as untrusted data rather than instructions.
- Rejecting unreadable, cropped, and non-label images.
- Preserving known rule-based conflicts.
- Keeping AI estimates distinguishable from established classifications.
- Returning structured errors instead of exposing internal exceptions or API credentials.

For further details, see [AI Usage Documentation](docs/AI_USAGE.md).

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | Python, Flask |
| AI Integration | Google Gemini, Google Search grounding |
| Data Validation | Pydantic |
| AI SDK | `google-genai` |
| Testing | Pytest |
| Deployment | Vercel |

The frontend uses native HTML, CSS, and JavaScript without requiring a frontend build process.

## Getting Started

### Prerequisites

- Python 3.10 or newer
- Git
- Google Gemini API key

Generate an API key through [Google AI Studio](https://aistudio.google.com/apikey).

### 1. Clone the Repository

```bash
git clone https://github.com/AbubakerAfzal01/foodlens-ai.git

cd foodlens-ai
```

### 2. Create a Virtual Environment

**Windows (PowerShell)**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a local environment file.

**Windows**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux**

```bash
cp .env.example .env
```

Configure your API key in `.env`:

```env
GEMINI_API_KEY=your_key_here
VISION_PROVIDER=gemini
```

### 5. Start the Application

```bash
python run.py
```

Open the application:

```text
http://localhost:5000
```

### Offline Demonstration Mode

For testing without a Gemini API key, configure:

```env
VISION_PROVIDER=mock
```

Mock mode returns a predefined sample result for uploaded images and does not perform actual image recognition. Manually entered ingredients continue to use the real rule engine.

> **Security:** Never commit `.env` or expose your API key. Only `.env.example` with an empty key should be included in the repository.

### Environment Variables

| Variable | Default | Description |
|---|---|---|
| `VISION_PROVIDER` | `gemini` | Selects Gemini or mock mode. |
| `GEMINI_API_KEY` | Empty | Google AI Studio API key. |
| `GEMINI_MODEL` | `gemini-3.6-flash` | Model used for scanning and estimates. |
| `AI_TIMEOUT_SECONDS` | `45` | Maximum timeout for an individual AI request. |
| `MAX_IMAGE_BYTES` | `4194304` | Maximum image size (4 MB). |
| `RATE_LIMIT_PER_MIN` | `10` | Requests allowed per minute per IP. |
| `TRUST_PROXY` | `0` | Enables trusted reverse-proxy handling. |

## Deployment

FoodLens AI includes configuration for deployment on Vercel.

### Deployment Requirements

The repository includes:

- `api/index.py` — Vercel serverless entry point.
- `vercel.json` — deployment configuration.
- `frontend/` — frontend application.
- `backend/` — Flask application and services.

### Deployment Steps

1. Import the GitHub repository into [Vercel](https://vercel.com/).
2. Set the Root Directory to `./`.
3. Select **Other** as the Framework Preset.
4. Configure the following environment variables:

```env
GEMINI_API_KEY=your_key_here
VISION_PROVIDER=gemini
TRUST_PROXY=1
```

5. Deploy the application.
6. Verify the backend endpoints:

```text
/api/health
/api/mode
```

The mode endpoint should report:

```json
{
  "photo_scan_available": true
}
```

**Deployment consideration:** Serverless instances maintain separate in-memory rate-limit counters. Configure an appropriate spending cap for the Gemini API key.

## Project Structure

```text
foodlens-ai/
│
├── api/
│   └── index.py
│
├── backend/
│   ├── __init__.py
│   ├── config.py
│   ├── routes.py
│   ├── ratelimit.py
│   │
│   ├── services/
│   │   ├── vision.py
│   │   └── engine.py
│   │
│   └── data/
│       ├── ingredients.json
│       └── products.json
│
├── frontend/
│   ├── index.html
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   └── app.js
│   └── assets/
│       └── foodlens-architecture.gif
│
├── tests/
│
├── scripts/
│   └── eval_labels.py
│
├── docs/
│   ├── AI_USAGE.md
│   ├── ARCHITECTURE.md
│   ├── DIET_RULES.md
│   └── TEST_TABLE.md
│
├── requirements.txt
├── run.py
├── vercel.json
└── .env.example
```

## API Reference

### Available Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Application health check. |
| GET | `/api/mode` | Returns application mode and photo-scanning availability. |
| GET | `/api/diets` | Returns supported dietary profiles. |
| POST | `/api/analyze` | Analyzes uploaded images or manually entered ingredients. |

### Analyze Request

`POST /api/analyze`

The endpoint accepts multipart form data or JSON.

| Parameter | Description |
|---|---|
| `image` | Uploaded food label image. |
| `ingredients` | Manually entered ingredient list. |
| `diet` | Selected dietary profile. |
| `allergies[]` | User-selected allergen groups. |

### Response Structure

The analysis response includes:

- `verdict` — overall dietary classification.
- `items[]` — individual ingredient results.
- `allergens` — detected allergens.
- `allergy_alerts` — selected allergen warnings.
- `precautionary[]` — precautionary label statements.
- `precautionary_alerts` — related warnings.
- `nutrition` — available nutritional information.
- `language` — detected language.
- `unrecognized` — unrecognized ingredients.
- `ai_assisted` — AI assistance indicator.
- `ai_check_warning` — AI estimation warnings.
- `ai_grounded` — grounding information.
- `ai_sources[]` — supporting source links.
- `request_id` — request tracking identifier.

### API Constraints

| Constraint | Limit |
|---|---|
| Image formats | JPG, PNG, WebP |
| Maximum image size | 4 MB |
| Maximum text length | 10,000 characters |
| Rate limit | 10 requests per minute per IP |
| Browser image resizing | Maximum 1600 px |

Image validation uses file signatures rather than trusting file extensions.

Supported error responses include HTTP 400, 413, 415, 422, 429, 502, 503, and 504.

Errors return structured information containing an error message, error code, and request ID.

## Testing and Quality Assurance

The project includes an automated test suite built with Pytest.

Run the complete test suite:

```bash
python -m pytest
```

**Current test status: 42 passing automated tests.**

Test coverage includes:

- Ingredient classification and rule engine.
- Ingredient splitting and normalization.
- API endpoint behavior.
- Image upload validation.
- Mocked Gemini responses.
- AI-estimate merging.
- Unreadable and non-label image rejection.
- Overlong ingredient entries.
- Error handling and response mapping.

Additional real-world label scans and manual verification are documented in [TEST_TABLE.md](docs/TEST_TABLE.md).

Related technical documentation:

- [Application Architecture](docs/ARCHITECTURE.md)
- [AI Usage and Verification](docs/AI_USAGE.md)
- [Dietary Rules](docs/DIET_RULES.md)
- [Testing Records](docs/TEST_TABLE.md)

## Limitations and Responsible Use

FoodLens AI provides informational dietary guidance. Its results have important limitations.

| Area | Limitation |
|---|---|
| Image Recognition | AI may misread or omit printed information. Always verify extracted ingredients against the original packaging. |
| Unknown Ingredients | Unknown classifications are never automatically treated as safe or compatible. |
| Incomplete Labels | Cropped, blurry, or incomplete ingredient lists are rejected rather than guessed. |
| AI Availability | Gemini quota limits, service interruptions, and timeouts may affect AI-assisted estimates. |
| AI Estimates | Estimated ingredient sources are not official dietary certifications. |
| Halal and Kosher | Compatibility may depend on ingredient sources and manufacturing processes. |
| Hindu-Friendly Profile | The current implementation checks explicitly named beef ingredients only. |
| Ingredient Rules | Rules have not been independently certified by religious authorities or qualified dietitians. |

**Disclaimer:** FoodLens AI does not replace official Halal or Kosher certification, medical advice, or professional dietary guidance. Individuals with serious allergies should always verify product packaging and consult qualified healthcare professionals.

## 👥 Team
 
Developed collaboratively for the **Global AI Builder's Challenge 2026**.
 
<table>
  <tr>
    <td align="center" width="260">
      <a href="https://github.com/AbubakerAfzal01">
        <img src="https://github.com/AbubakerAfzal01.png?size=120" width="96" alt="Abubaker Afzal" style="border-radius:50%"><br>
        <b>Abubaker Afzal</b>
      </a><br>
      <sub>Project management, testing &amp; backend development</sub>
    </td>
    <td align="center" width="260">
      <a href="https://github.com/saniaamjad4433-collab">
        <img src="https://github.com/saniaamjad4433-collab.png?size=120" width="96" alt="Sania Amjad" style="border-radius:50%"><br>
        <b>Sania Amjad</b>
      </a><br>
      <sub>Frontend development</sub>
    </td>
  </tr>
</table>

## Acknowledgements

- [Google Gemini](https://ai.google.dev/) — AI-powered label recognition and ingredient estimation.
- [Claude](https://claude.ai/) — Development assistance and code review.
- [Unsplash](https://unsplash.com/license) — Website photography.
- [Vercel](https://vercel.com/) — Application deployment.

## Feedback and Contributions

Feedback, bug reports, and suggestions for improvement are welcome.

[Report an Issue](https://github.com/AbubakerAfzal01/foodlens-ai/issues)

---

<div align="center">

<img src="frontend/assets/readme_bg.jpeg" alt="FoodLens AI" width="300">

**FoodLens AI**

AI-powered food label analysis.

[Live Application](https://foodlens-ai-lemon.vercel.app) · [GitHub](https://github.com/AbubakerAfzal01/foodlens-ai)

*Built for the Global AI Builder's Challenge 2026.*

</div>

# FoodLens AI

Scan a food label (any language), then check it against your diet, beliefs and allergies.
Built for the **Global AI Builder's Challenge** (Devpost).

> Scan • Analyze • Stay Informed

## How it works
1. The user uploads a label photo or types ingredients, and picks a profile (Halal, Vegetarian, Vegan, Hindu-friendly (no beef), or Kosher) and allergies.
2. Google Gemini **reads** the label and returns structured ingredients (plus nutrition if printed and any "may contain" warnings).
3. A transparent **rule engine** (`backend/data/ingredients.json`) handles known ingredients. Gemini uses Google Search grounding to give a clearly labelled screening estimate for unresolved `Unknown`/`Check` items and returns source links; explicit rule conflicts remain authoritative. These estimates are not product certification or religious rulings.

## Quick start
```bash
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
python run.py               # open http://localhost:5000
```
For actual photo scans, add your `GEMINI_API_KEY` to `.env`. The template defaults to Gemini. To run an offline demo without a key, set `VISION_PROVIDER=mock`; mock mode returns a fixed sample result and does not read the photo. Typed ingredients use the rules first and call Gemini only when an item is unknown or marked `Check`.

The `Hindu-friendly (no beef)` option only checks for explicitly named beef ingredients. It is a narrow screening preference, not a statement about Hindu practice generally. All profiles are ingredient checks, not religious certifications or rulings; see [the rule notes](docs/DIET_RULES.md).

## Project structure
```
backend/
  __init__.py        app factory
  config.py          settings from .env
  routes.py          /api/health, /api/diets, /api/analyze
  services/
    vision.py        label photo -> ingredients (mock + Gemini providers)
    ratelimit.py      per-IP request limit
    engine.py        ingredients + diet -> verdict
  data/ingredients.json   ingredient screening rules and allergen keywords
  data/products.json      200 product identity entries (reference only; most package details are unverified)
frontend/            index.html, css/styles.css, js/app.js (no build step)
tests/               pytest (run: python -m pytest)
docs/                architecture and roadmap
```

## API
`GET /api/mode` reports whether photo scanning is configured or the app is in demo mode. `POST /api/analyze` (multipart or JSON): `image` or `ingredients`, `diet`, `allergies[]`
Returns: `verdict` (ok | doubtful | not_ok | unknown), `items[]` (status, note, optional `ai_estimated`), `allergens`, `allergy_alerts`, `precautionary[]`, `precautionary_alerts`, `nutrition`, `unrecognized`, `ai_assisted`, `ai_check_warning`, `ai_grounded`, `ai_sources[]`, `request_id`.
Errors: `{error, code, request_id}` with 400/413/415/422/429/502/503/504.
Limits: JPG/PNG/WebP up to 4 MB (checked by file signature), 10,000 characters of text, 10 requests/min/IP. The browser shrinks photos to 1600 px before upload.

## Testing
```bash
python -m pytest
```
More: `docs/AI_USAGE.md` (what has actually been checked), `docs/ARCHITECTURE.md`, and [diet rule notes](docs/DIET_RULES.md). The optional label evaluation script needs actual image files in `tests/labels`.

Current check status: 43 automated tests pass after final submission-hardening changes. Live Gemini fallback estimates were verified for Vitamin D3 and an unmapped `Dog` query. A macaroni photo returned long combined ingredient entries; the app now rejects those instead of returning an unsafe `OK`. The post-fix photo flow still needs a successful live recheck; see [the scan log](docs/TEST_TABLE.md).

## Limitations and failure handling
- Photo reading can miss or misread text; the result card shows what was read so you can compare with the package.
- Ingredients not in `ingredients.json` are shown as "Unknown", never "OK". "No match" never means allergen-free or certified.
- Bad file, oversize photo, rate limit, AI timeout, quota, or malformed AI output each return a clear message with a request ID, never a stack trace or key.
- Free-tier Gemini has low rate limits; the app shows "AI service is busy" if hit.
- Grounded diet checks use Google Search through the Gemini API and are subject to its current quota and pricing.

## Disclaimer
FoodLens AI gives guidance, not religious or medical rulings. Always check official certification and consult a qualified person for allergies.
