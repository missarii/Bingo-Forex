# Forex Prediction & Trading Game Platform — Implementation Plan

This document outlines the architecture, data models, thread execution pools, integration strategies, and frontend styling for the Forex Prediction & Trading Game Platform.

The platform is designed as a **Modular Monolith** in Java 21 and Spring Boot 3. It serves a compiled **React + Vite** frontend directly from its static resources, enabling the entire stack to be launched with a single execution of the backend, while providing full Docker support for PostgreSQL, Redis, Kafka, and ClickHouse in high-scale environments.

---

## Architecture Overview

To achieve senior-level credentials and ensure seamless local testing, the platform features a **Dual-Profile Architecture**:

1. **`local` (Default Profile)**:
   - **Database**: PostgreSQL (or SQLite/H2 fallback if local PG is not running)
   - **Cache**: In-memory `ConcurrentHashMap` with simulated TTLs (instead of Redis)
   - **Messaging**: Local Spring `ApplicationEventPublisher` (instead of Kafka)
   - **Analytics**: PostgreSQL analytics logs (instead of ClickHouse)
   - *This allows the entire system to boot up instantly with zero external dependencies.*

2. **`docker` (Enterprise Profile)**:
   - **Database**: PostgreSQL
   - **Cache**: Redis (using Redisson for distributed locking and Leaderboards)
   - **Messaging**: Apache Kafka (using real event streaming)
   - **Analytics**: ClickHouse (for high-volume historical prediction reporting)

```
                       [ User Browser (WebSocket & REST) ]
                                       │
                                       ▼
                     [ Spring Boot Backend (Single Port 8080) ]
                                       │
                ┌──────────────────────┴──────────────────────┐
                ▼                                             ▼
       [ REST API Endpoints ]                       [ WebSockets Server ]
   (Auth, Wallet, Bets, Analytics)              (Live Prices, Bet Settlements)
                │                                             │
                ├─────────────────────────────────────────────┤
                ▼                                             ▼
   [ Price Processing Pool ]                         [ Settlement Workers ]
 (20 Thread Generator: Forex & Crypto)             (50 Worker Thread Engine)
                │                                             │
                └──────────────┬──────────────────────────────┘
                               ▼
                    [ Event Dispatcher Bus ]
                     (Spring Events / Kafka)
                               │
            ┌──────────────────┼──────────────────┐
            ▼                  ▼                  ▼
     [ PostgreSQL ]         [ Redis ]        [ ClickHouse ]
    (Users, Wallet,       (Leaderboard,       (Analytics,
      Bets, Logs)          Live Prices)         Reports)
```

---

