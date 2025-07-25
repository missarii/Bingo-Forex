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

### State Management

| Pattern | Role |
|---------|------|
| **React `useState`** | Local UI state (prices, predictions, wallet, notifications) |
| **React `useEffect`** | WebSocket lifecycle, countdown timers, settlement triggers |
| **React `useRef`** | Candlestick history buffer (avoids render thrashing) |
| **`fetch` API** | REST calls to Spring Boot backend (login, deposit, bets) |

### Build & Packaging

| Tool | Role |
|------|------|
| **Vite `build`** | Bundles SPA into `frontend/dist/` |
| **`tsc -b`** | Strict TypeScript compilation check before bundling |
| **Maven `resources` plugin** | Copies `frontend/dist/` → `target/classes/static/` at build time |

---

## Backend Stack

### Core Framework

| Technology | Version | Role |
|------------|---------|------|
| **Java** | 21 (OpenJDK) | Primary language — Virtual Threads capable |
| **Spring Boot** | 3.2.5 | Application framework (auto-config, embedded Tomcat) |
| **Maven** | 3.9.x | Dependency management & build lifecycle |

### Web Layer

| Technology | Role |
|------------|------|
| **Spring MVC** (`spring-boot-starter-web`) | REST API controllers (`/api/**`) |
| **Spring WebSocket** (`spring-boot-starter-websocket`) | Native WebSocket handler for real-time price broadcast |
| **`@CrossOrigin`** | CORS policy — allows React dev server + production |
| **`TextWebSocketHandler`** | Thread-safe session pool with `CopyOnWriteArraySet` |

### Data Layer

| Technology | Version | Role |
|------------|---------|------|
| **Spring Data JPA** | 3.2.x | Repository interfaces — zero-boilerplate CRUD |
| **Hibernate ORM** | 6.4.x | JPA provider — schema DDL generation |
| **H2 Database** | 2.x | In-memory DB for `local` profile (zero dependencies) |
| **PostgreSQL** | 16 | Production DB for `docker` profile |
| **HikariCP** | — | High-performance JDBC connection pool |
| **H2 Web Console** | — | Dev tool at `/h2-console` for SQL inspection |

### Entity & Persistence Design

| Entity | Key Design Decision |
|--------|---------------------|
| `User` | `@Column(unique=true)` username — idempotent `getOrCreate` on login |
| `Wallet` | `@Version` optimistic locking — safe concurrent balance updates |
| `Bet` | Status FSM: `ACTIVE → WON / LOST` — `@Column settledAt` for audit |
| `Transaction` | Immutable audit ledger — append-only, never updated |

### Concurrency Architecture
