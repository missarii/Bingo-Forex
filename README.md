# BINGO Forex — DeFi Prediction Market Platform

<div align="center">
  <img src="https://img.shields.io/badge/BINGO%20Forex-DeFi%20Prediction%20Market-00f2fe?style=for-the-badge&labelColor=070913" />
  <br/><br/>

  <!-- Backend -->
  ![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
  ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
  ![Spring WebSocket](https://img.shields.io/badge/WebSocket-Spring-6DB33F?style=flat-square&logo=spring&logoColor=white)
  ![Hibernate](https://img.shields.io/badge/Hibernate-6.4-59666C?style=flat-square&logo=hibernate&logoColor=white)
  ![Maven](https://img.shields.io/badge/Maven-3.9-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

  <!-- Frontend -->
  ![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
  ![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white)
  ![Vite](https://img.shields.io/badge/Vite-8.x-646CFF?style=flat-square&logo=vite&logoColor=white)
  ![CSS3](https://img.shields.io/badge/CSS3-Glassmorphic-1572B6?style=flat-square&logo=css3&logoColor=white)

  <!-- Databases -->
  ![H2](https://img.shields.io/badge/H2-In--Memory-004088?style=flat-square&logo=h2&logoColor=white)
  ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat-square&logo=postgresql&logoColor=white)
  ![ClickHouse](https://img.shields.io/badge/ClickHouse-24-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)
  ![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white)

  <!-- DevOps -->
  ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
  ![Kafka](https://img.shields.io/badge/Apache%20Kafka-3.6-231F20?style=flat-square&logo=apachekafka&logoColor=white)
  ![Git](https://img.shields.io/badge/Git-GitHub-F05032?style=flat-square&logo=git&logoColor=white)

  <br/>
  <strong>A high-performance Forex & Crypto prediction trading simulation platform — built as a senior-level Java + React portfolio showcase.</strong>
</div>

---

## 📌 Overview

**BINGO Forex** is a fully functional, production-grade **DeFi-style prediction market** where users forecast whether Forex and Crypto asset prices will go UP or DOWN within a chosen time window. Correct predictions earn a **1.85× payout**.

Architecturally, it is a **modular monolith** — a single Spring Boot executable JAR that:
- Serves the React SPA as embedded static assets
- Exposes REST APIs and a native WebSocket endpoint
- Runs a 20-thread price engine and 50-thread settlement engine concurrently
- Persists all data to H2 (local) or PostgreSQL (Docker)
