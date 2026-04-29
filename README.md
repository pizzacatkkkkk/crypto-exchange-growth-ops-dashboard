# Crypto Exchange Growth & Trading Operations Dashboard

A Java full-stack mock of a centralized exchange's internal operations back office — built to demonstrate Growth / Product Operations capability for CEX hiring, not to ship a real exchange.

> **Independent Learning Project Disclaimer**
> This project is an independent learning project. It is **not** affiliated with Binance, OKX, Bybit, Coinbase, or Bitget. All exchange references are based on publicly available information (websites, blogs, public announcements, public job descriptions). No internal data, proprietary designs, trademarks, or confidential business logic is reproduced.

---

## Why this project

Most Java learning projects look like a generic e-commerce cart. This one is built for a specific question: **can the author talk to a CEX engineering team about growth, funnels, campaign ROI, and user lifecycle in their own language?**

The answer is supposed to come from the system itself — not from a slideshow.

## What it covers

- **User management** — UID, KYC status, country, registration timeline, VIP tier
- **User segmentation** — new / KYC-only / deposited-not-traded / active / VIP / dormant
- **Deposit & trading records** — spot + futures, fees, volumes
- **Campaign management** — onboarding, trading volume, referral, rebate
- **Reward system** — bonus, points, fee rebate, coupon, status
- **Referral & affiliate tracking** — conversion funnel, commission
- **Dashboards** — Growth Funnel, Trading Volume, Fee Revenue, Campaign ROI, Lifecycle, Exchange Benchmark
- **Admin** — role-based permission, audit log

## Five exchange case studies

Public-data research feeds the dashboard's "Exchange Benchmark" view. One exchange per phase:

| Phase | Exchange | Focus |
|---|---|---|
| Weeks 1–3 | Binance | New user funnel: registration → KYC → first deposit → first trade |
| Weeks 4–6 | Coinbase | Compliance-heavy onboarding, KYC drop-off, lifecycle stages |
| Weeks 7–9 | Bybit | Earn / trading campaign / AUM growth |
| Weeks 10–12 | OKX | Growth experiment, A/B framework, product ops metrics |
| Weeks 13–15 | Bitget | Affiliate / copy trading / trader leaderboard |
| Week 16 | All five | Cross-exchange benchmark + interview narrative |

Research notes live in [`docs/case-studies/`](docs/case-studies). Every claim cites a public source.

## Tech stack

| Layer | Choice |
|---|---|
| Backend | Java 21, Spring Boot 3.x, Spring Data JPA, Spring Security |
| Database | PostgreSQL 16 |
| Frontend | React + TypeScript, Tailwind |
| API | REST, OpenAPI (Swagger UI) |
| Auth | JWT |
| Tooling | Maven, Docker, IntelliJ IDEA, Bruno |

## Status

**Pre-Course Day 0 — 2026-04-29.** Course officially starts 2026-05-13. Current focus: project skeleton, planning docs, environment setup. See [`docs/pre-course.md`](docs/pre-course.md).

## Roadmap

The full 16-week curriculum is in [`docs/learning-plan.md`](docs/learning-plan.md). Headline:

```
Weeks 1–3   Java fundamentals + domain modeling      → Binance case study
Weeks 4–6   SQL + JDBC + DAO + first PostgreSQL DB    → Coinbase case study
Weeks 7–9   Spring Boot + JPA + REST API              → Bybit case study
Weeks 10–12 Auth, RBAC, audit log                    → OKX case study
Weeks 13–15 React frontend + dashboard wiring         → Bitget case study
Week 16     Docker, deploy, portfolio, interview prep
```

## About the author

Web3 growth operator (Lootex / Biru.gg: 3K → 100K Twitter, 1.7M on-chain transactions, 180K unique wallets) and former e-commerce brand manager (momo.com: 12× brand growth). Designer background. Currently transitioning toward CEX Growth / Product Operations roles in 2026 H2.

## License

Code: MIT. Documentation and research notes: CC BY 4.0.
