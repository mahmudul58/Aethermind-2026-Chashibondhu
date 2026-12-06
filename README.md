# ChashiBondhu | চাষিবন্ধু

**Plan the crop. Protect the harvest. Preserve the profit.**

An AI-powered crop-cycle companion that helps small farmers in Bangladesh pick the right crop and variety, decide the right harvest day before a disaster, and store produce in nearby solar-powered mini cold hubs.

---

## Table of contents

1. [About](#about)
2. [Project status](#project-status)
3. [The problem](#the-problem)
4. [The solution](#the-solution)
5. [UN SDG alignment](#un-sdg-alignment)
6. [Planned technology](#planned-technology)
7. [Repository structure](#repository-structure)
8. [Run the mockup locally](#run-the-mockup-locally)
9. [AI and third-party tools disclosure](#ai-and-third-party-tools-disclosure)
10. [Team](#team)
11. [License](#license)

## About

ChashiBondhu is our entry for **Aethermind 2026: The National Innovation Challenge**, hosted by the BRAC University Computer Club (BUCC), in the **Agriculture (Agro / Agritech)** category. The competition theme is *AI and Software for Social Good with a Sustainable Business Model*.

Pilot area: **Shibganj and Gabtali upazilas, Bogura**, starting with tomato and brinjal.

## Project status

| Phase | Dates | What this repository contains |
|---|---|---|
| Round 1: Preliminary submission | Nov 25 - Dec 5, 2026 | Static frontend mockup (`index.html`) and documentation only |
| Round 3: Product building | Dec 11 (12:00 PM) - Dec 20, 2026 | Backend, database and AI code, written and committed in this window |
| Round 4: Demo Day | Dec 21, 2026 | Code freeze at 02:00 PM |

> **Round 1 note:** this repository contains no backend, database, API integration or AI/ML code yet. The mockup is frontend-only and uses hard-coded demo data, as the competition rules require.

## The problem

Small farmers lose income at three points of the crop cycle, and nothing connects them:

1. **Before sowing:** crops and varieties are chosen by habit or a neighbour's advice, not by soil, season or market demand.
2. **Before harvest:** before floods, cyclones or heavy rain, farmers cannot tell whether the crop is mature enough to cut early.
3. **After harvest:** affordable, reliable cold storage is missing in rural areas, so produce spoils or is sold at the lowest price.

Sources and evidence are in the pitch deck (`docs/ChashiBondhu_Pitch_Deck.pdf`).

## The solution

| Stage | What the farmer does | What the system does |
|---|---|---|
| **Plan** (before sowing) | Enters location, land type and season | Ranks crops and varieties for local soil, season, rainfall and prices, and explains why in Bangla |
| **Protect** (before harvest) | Logs sowing date and variety once | Estimates crop maturity, reads weather and disaster forecasts, and sends an SMS or app alert: harvest now, harvest part, or wait |
| **Preserve** (after harvest) | Taps "I will harvest X kg" | Finds the nearest solar mini cold hub with free space, books a slot, and suggests a selling window |

Cold-hub operators get a dashboard for capacity, bookings and payments.

## UN SDG alignment

| Target | Focus |
|---|---|
| **2.3** (primary) | Productivity and income of small-scale food producers |
| **12.3** | Reduce food loss along production and supply chains, including post-harvest |
| **13.1** | Strengthen resilience to climate-related hazards |

## Planned technology

To be built from Dec 11, 2026, 12:00 PM.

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
chashibondhu/
├── index.html        # Round 1 static frontend mockup (demo data only)
├── README.md
├── LICENSE.md        # MIT
└── docs/
    ├── ChashiBondhu_Pitch_Deck.pdf
    └── video_script.md
```

## Run the mockup locally

No build step or dependencies. Clone the repository and open `index.html` in any browser.

```bash
git clone https://github.com/YOUR_USERNAME/chashibondhu.git
cd chashibondhu
# then open index.html in your browser
```

## AI and third-party tools disclosure

As required by the competition rules (Section 7.2), every AI tool and outside service used is listed here. This table will be updated as the project grows.

| Tool | Used for |
|---|---|
| Claude (Anthropic) | Helped draft and polish the pitch deck text, video script, README, and the HTML/CSS of the static mockup |
| Google Fonts (Inter, Hind Siliguri) | Typography in the mockup |

No image or video in this repository is fully AI-generated. *(Update this line if that changes.)*

## Team

| Role | Name | University | Department | GitHub |
|---|---|---|---|---|
| Team leader | [Name] | [University] | [Department] | [@username](https://github.com/username) |
| Member | [Name] | [University] | [Department] | [@username](https://github.com/username) |
| Member | [Name] | [University] | [Department] | [@username](https://github.com/username) |
| Member | [Name] | [University] | [Department] | [@username](https://github.com/username) |

## License

Released under the [MIT License](LICENSE.md). The team keeps ownership of the product and code; the license makes the code open source, as the competition requires.
