# BINGO Forex — User Manual

> **BINGO Forex** is a DeFi-style Forex and Crypto prediction simulation platform. Predict whether an asset price will go UP or DOWN, earn virtual payouts, and compete on the leaderboard. No real money is ever used.

---

## Table of Contents

1. [Getting Started — Login](#1-getting-started--login)
2. [Dashboard Overview](#2-dashboard-overview)
3. [Reading the Live Ticker Bar](#3-reading-the-live-ticker-bar)
4. [Reading the Candlestick Chart](#4-reading-the-candlestick-chart)
5. [Placing a Prediction](#5-placing-a-prediction)
6. [Monitoring Active Positions](#6-monitoring-active-positions)
7. [Settlement — Win & Loss Resolution](#7-settlement--win--loss-resolution)
8. [Wallet Management](#8-wallet-management)
9. [Copy Trading](#9-copy-trading)
10. [AI Trading Co-Pilot](#10-ai-trading-co-pilot)
11. [Leaderboard](#11-leaderboard)
12. [ClickHouse Analytics](#12-clickhouse-analytics)
13. [Logging Out](#13-logging-out)

---

## 1. Getting Started — Login

When you first open **http://localhost:8080/**, you will see the **BINGO Forex** login screen — a glowing modal overlay on a dark background.

### Steps:
1. Click the **"Trader Identity"** input field — it auto-focuses on page load.
2. Type a username of **at least 3 characters** (e.g. `AlphaTrader99`).
3. The **Launch Platform** button will activate once 3+ characters are entered.
4. Click **Launch Platform**.

> **What happens behind the scenes:** Your username is registered in the backend database (H2 in-memory). A wallet with **$5,000 mock credits** is automatically created for you. If you log in again with the same username, your existing wallet balance is restored.

---

## 2. Dashboard Overview

After login, the full trading dashboard loads with these main zones:

```
┌─────────────────────────────────────────────────────────────┐
│  HEADER: BINGO Forex logo · Active username · Logout        │
├─────────────────────────────────────────────────────────────┤
│  TICKER BAR: EUR/USD · GBP/USD · BTC/USD · ETH/USD · ...   │
├───────────────────────────────┬─────────────────────────────┤
│                               │  Betting Panel              │
│   Candlestick Chart           │  Wallet Card                │
│   (OHLC Canvas)               │  AI Co-Pilot                │
│                               │  Copy Trading               │
│   Active Positions            │  ClickHouse Analytics       │
│   Settlement History          │  Leaderboard                │
└───────────────────────────────┴─────────────────────────────┘
```

---

## 3. Reading the Live Ticker Bar
