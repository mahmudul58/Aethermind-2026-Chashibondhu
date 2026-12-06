# ChashiBondhu | চাষিবন্ধু

**Plan the crop. Protect the harvest. Preserve the profit.**

An AI-powered crop-cycle companion that helps small farmers in Bangladesh pick the right crop and variety, decide the right harvest day before a disaster, and store produce in nearby solar-powered mini cold hubs, so more of what they grow becomes income.

Submission for **Aethermind 2026: The National Innovation Challenge** (BRAC University Computer Club). Category: **Agriculture (Agro / Agritech)**.

- **Live mockup:** [paste deployed link here]
- **Pitch deck (PDF):** [paste Google Drive link here]
- **Video pitch:** [paste YouTube link here]

---

## Project status

| Phase | Dates | What this repository contains |
|---|---|---|
| Round 1: Preliminary submission | Nov 25 - Dec 5, 2026 | Static frontend mockup (`index.html`) and documentation only |
| Round 3: Product building | Dec 11 (12:00 PM) - Dec 20, 2026 | Backend, database and AI code will be written and committed in this window |
| Round 4: Demo Day | Dec 21, 2026 | Code freeze at 02:00 PM |

> **Round 1 note:** no backend, database, API integration or AI/ML code exists in this repository yet. The mockup uses hard-coded demo data and is frontend-only, as required by the competition rules.

## The problem

Small farmers lose income at three points of the crop cycle, and nothing connects them:

1. **Before sowing:** crops and varieties are chosen by habit or a neighbour's advice, not by soil, season or market demand.
2. **Before harvest:** before floods, cyclones or heavy rain, farmers cannot tell whether the crop is mature enough to cut early.
3. **After harvest:** affordable, reliable cold storage is missing in rural areas, so produce spoils or is sold at the lowest price.

Pilot area: **Shibganj and Gabtali upazilas, Bogura**, starting with tomato and brinjal. Sources and evidence are in the pitch deck.

## The solution

| Stage | What the farmer does | What the system does |
|---|---|---|
| **Plan** (before sowing) | Enters location, land type and season | Ranks crops and varieties for local soil, season, rainfall and prices, and explains why in Bangla |
| **Protect** (before harvest) | Logs sowing date and variety once | Estimates crop maturity, reads weather and disaster forecasts, and sends an SMS or app alert: harvest now, harvest part, or wait |
| **Preserve** (after harvest) | Taps "I will harvest X kg" | Finds the nearest solar mini cold hub with free space, books a slot, and suggests a selling window |

Cold-hub operators get a dashboard for capacity, bookings and payments.

## UN Sustainable Development Goals

- **Target 2.3** (primary): productivity and income of small-scale food producers
- **Target 12.3:** reduce food loss along production and supply chains, including post-harvest
- **Target 13.1:** strengthen resilience to climate-related hazards

## Planned technology (built from Dec 11)

| Layer | Planned technology |
|---|---|
| Frontend | Bangla-first PWA (React + Tailwind CSS), voice input, SMS fallback |
| Backend and database | FastAPI (Python) + PostgreSQL |
| AI 1: Crop-variety engine | ML model plus agronomy rules on public soil, season, yield and price data |
| AI 2: Harvest-risk engine | Crop-stage model plus weather and disaster forecast data |
| AI 3: Bangla explainer | LLM grounded on curated extension guidelines (retrieval) |
| Alerts | SMS gateway and push notifications |

## Repository structure

```
.
├── index.html        # Round 1 static frontend mockup (demo data only)
├── README.md
├── LICENSE           # MIT
└── docs/
    ├── ChashiBondhu_Pitch_Deck.pdf
    └── video_script.md
```

## Run the mockup locally

No build step is needed. Open `index.html` in a browser. It is a single static file.

## AI and third-party tools disclosure

As required by the competition rules (Section 7.2), all AI tools and outside services used are listed here. This list will be updated as the project grows.

| Tool | Used for |
|---|---|
| Claude (Anthropic) | Helped draft and polish the pitch deck text, the video script, the README, and the HTML/CSS of the static mockup |
| Google Fonts (Inter, Hind Siliguri) | Typography in the mockup |

No images or videos in this repository are fully AI-generated. [Update this table if that changes.]

## Team

| Role | Name | University | Department | GitHub |
|---|---|---|---|---|
| Team leader | [Name] | [University] | [Department] | [@username] |
| Member | [Name] | [University] | [Department] | [@username] |
| Member | [Name] | [University] | [Department] | [@username] |
| Member | [Name] | [University] | [Department] | [@username] |

## License

Released under the [MIT License](LICENSE). The team keeps ownership of the product and code; the license makes the code open source as the competition requires.
