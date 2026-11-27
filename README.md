> [!IMPORTANT]
> **🏆 HACKATHON PROJECT** — Shutter was built for the **Idea2Impact Hackathon**. This repository is the team's hackathon submission, built and shipped under time pressure.

# Shutter

**AI-powered retail operations platform for Indian kirana stores.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-shutter--idea2impact.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://shutter-idea2impact.vercel.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Gemini](https://img.shields.io/badge/AI-Gemini%202.5%20Flash-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev)

Shutter gives neighborhood retailers the tools that large chains take for granted: real-time inventory, QR billing with GST, AI-powered restock advice, peer-to-peer surplus trading, and a live map of local demand — all in one dashboard.

👉 **Live app:** [shutter-idea2impact.vercel.app](https://shutter-idea2impact.vercel.app)

---

## ✨ Features

- **Inventory management** — track stock, low-stock alerts, dead/surplus stock flags, and AI restock recommendations.
- **QR billing** — itemized bills with GST, barcode scanning, and cash / UPI / card payments.
- **Genie AI assistant** — natural-language answers about your store, powered by Gemini with local demand signals injected into the context.
- **Trade matching** — match surplus stock with nearby retailers, compare distance and match scores, and negotiate trades.
- **Demand heatmaps** — visualize crowdsourced demand on a Leaflet heatmap to spot expansion opportunities.
- **Community campaigns** — petition for new stores, categories, or brands in a neighborhood and collect signatures.
- **Pindrops (B2C)** — consumers drop pins for products they want, creating demand signals retailers can act on.

## 🧱 Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| State & routing | TanStack Query, React Router v7 |
| Backend | Hono, tRPC 11 |
| Database | Drizzle ORM, MySQL |
| Auth | Supabase Auth, Kimi OAuth, Google Sign-In |
| AI | Google Gemini 2.5 Flash |
| Maps | Leaflet, Leaflet.heat |
| Hosting | Docker, Vercel (serverless), or Node.js |

## 📁 Repository Layout

```text
.
├── app/                  # The fullstack application
│   ├── api/              # Hono server + tRPC routers
│   ├── contracts/        # Shared types, constants, errors
│   ├── db/               # Drizzle schema and migrations
│   ├── public/           # Static assets
│   └── src/              # React frontend
├── PRODUCTION_READINESS_AUDIT.md
└── README.md
```

See [`app/README.md`](app/README.md) for setup, environment variables, and deployment details, and [`app/ARCHITECTURE.md`](app/ARCHITECTURE.md) for the architecture deep dive.

## 🚀 Quick Start

```bash
cd app
npm install
cp .env.example .env     # fill in DATABASE_URL, Supabase, Google, Gemini keys
npm run db:push          # create the database schema
npm run dev              # http://localhost:5173
```

Requires Node.js 20+ and a MySQL database.

## 📜 License

MIT
