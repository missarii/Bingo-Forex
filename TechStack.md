# BINGO Forex — Technology Stack

> A full-stack, monolithic architecture designed for high-concurrency backend processing and a premium real-time trading UI. Built as a senior-level portfolio showcase.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                     BINGO Forex Monolith                         │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │              React SPA (served as static files)            │  │
│  │   TypeScript · Vite · Canvas Charts · WebSocket Client     │  │
│  └────────────────────────┬───────────────────────────────────┘  │
│                           │  HTTP / WebSocket                    │
│  ┌────────────────────────▼───────────────────────────────────┐  │
│  │              Spring Boot 3 (Tomcat embedded)               │  │
│  │                                                            │  │
│  │  REST Controllers   WebSocket Handler   Scheduled Tasks    │  │
│  │       │                    │                   │           │  │
│  │  UserService          PriceProcessingPool  SettlementEngine│  │
│  │  WalletService        (20 threads)         (50 threads)    │  │
│  │  BetService                                                │  │
│  │       │                                                    │  │
│  │  Spring Data JPA ──────────────────────────────────────▶  │  │
│  │  (Hibernate 6)              H2 (local) / PostgreSQL        │  │
│  └────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Frontend Stack

### Core Framework

| Technology | Version | Role |
|------------|---------|------|
| **React** | 19.x | Component-based UI framework |
| **TypeScript** | 5.x | Strict type safety across all components |
| **Vite** | 8.x | Ultra-fast build tool & dev server (HMR) |

### UI & Styling

| Technology | Version | Role |
|------------|---------|------|
| **Vanilla CSS** | — | Custom dark glassmorphic design system |
| **CSS Custom Properties** | — | Design tokens (colors, spacing, shadows) |
| **Google Fonts** | — | `Outfit` (UI) + `JetBrains Mono` (financial data) |
| **Lucide React** | latest | Consistent SVG icon library |
| **HTML5 Canvas API** | — | High-performance OHLC candlestick chart rendering |

### Real-Time Communication

| Technology | Role |
|------------|------|
| **Native WebSocket API** | Connects to Spring Boot `/ws/prices` for live tick stream |
| **Brownian Motion Fallback** | Client-side price simulation when backend is unreachable |
