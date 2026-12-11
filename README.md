# Civic Intelligence Platform

[![CI](https://github.com/sujalkumar1029-gif/civic-intelligence-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/sujalkumar1029-gif/civic-intelligence-platform/actions/workflows/ci.yml)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

An AI-powered analytics dashboard that helps governments and organizations understand citizen concerns by analyzing feedback from social media, complaint portals, and surveys.

The platform uses Natural Language Processing (NLP) and data visualization to identify major civic issues such as traffic congestion, pollution, infrastructure problems, and public grievances.

---

## Features

* Real-time citizen complaint analysis
* Sentiment analysis using AI/NLP
* Interactive dashboard with charts and insights
* Issue hotspot visualization
* AI-based policy insights and recommendations
* Complaint analyzer for quick issue detection

---

## Status

This repository is a **front-end prototype**. The dashboard runs on sample complaint data defined in the components; the NLP/API integration described under "Future Improvements" is not wired up yet. The UI, charts, and interaction flows are complete enough to demo.

---

## Dashboard Components

* Sidebar navigation
* Statistics cards for civic metrics
* Sentiment analysis charts
* Complaint trend visualization
* Issue category charts
* City issue heatmap
* AI insights panel
* Complaint analyzer tool

---

## Tech Stack

Frontend

* Next.js
* React
* Tailwind CSS

Data Visualization

* Recharts 2.15

AI / NLP (planned integration)

* Python
* HuggingFace Transformers
* BERT models

---

## Project Structure

```
app/
  layout.tsx
  page.tsx
  globals.css

components/
  dashboard/
    sidebar.tsx
    header.tsx
    stats-cards.tsx
    sentiment-chart.tsx
    complaints-chart.tsx
    issues-chart.tsx
    city-heatmap.tsx
    ai-insights.tsx
    complaint-analyzer.tsx

public/
```

---

## Getting Started

**Requirements:** Node.js 20.9 or newer.

Install dependencies from the lockfile:

```bash
npm ci
```

Run the development server:

```bash
npm run dev
```

Open the application in your browser:

```
http://localhost:3000
```

Type-check and build for production:

```bash
npm run typecheck
npm run build
```

---

## Future Improvements

* Real social media data integration
* Government open data APIs
* Advanced BERT-based sentiment analysis
* Geographic issue heatmaps
* AI policy recommendation engine
* Real-time monitoring system

---

## Use Case

The platform can help governments and civic organizations:

* Detect emerging public issues early
* Understand citizen sentiment
* Prioritize infrastructure improvements
* Support data-driven policy decisions

---

## Author

Sujal Kumar
B.Tech CSE (AI & ML)

Suraj Jaiswal 
B.Tech CSE (AI & ML)

Parth Tambe 
B.Tech CSE (AI & ML)


---

## License

MIT — see [LICENSE](LICENSE).
