# 🌟 MiniLedger — Modular Mini‑ERP Architecture

**MiniLedger** is a GitHub organization dedicated to a **modular mini‑ERP** system, designed to showcase a modern, clean and realistic architecture.

This project features:

- Clean Architecture  
- Clear separation of responsibilities  
- Independent services (Auth, Core, Worker, Webapp)  
- Synchronous (REST) and asynchronous (MQ) communication  
- Orchestration via Docker Compose  
- Unit, integration and end‑to‑end testing  

MiniLedger is not a commercial product:  

👉 **It's a small educational project**, designed to demonstrate how to structure a professional multi‑service system.

---

## 🧱 Repository structure

The organization contains several specialized repositories:

- **miniledger** — central repository: documentation, architecture, docker‑compose, scripts, E2E  
- **miniledger-auth** — authentication and user management (Django + DRF + JWT)  
- **miniledger-core** — business engine: pricing, validation, tax, workflows (FastAPI)  
- **miniledger-worker** — asynchronous worker (Redis/RabbitMQ) for invoice generation  
- **miniledger-webapp** — user interface (Vue 3 + TypeScript)

Each service is independent, versionable, testable and deployable separately.

---

## 🎯 Project objectives

MiniLedger is designed to:

- Illustrate a realistic modular architecture  
- Practice separating Users/Auth from Business/Core  
- Implement clean and testable business rules  
- Demonstrate a complete asynchronous workflow  
- Provide a professional example for a technical portfolio  

---

## 🚀 Start the entire system

From the central repository:

```bash
docker compose up --build
```

All services start automatically.

---

## 📚 Documentation

The complete documentation (diagrams, OpenAPI, architecture, workflows) is available in the central **miniledger** repository.

---

## 🤝 Contributions

MiniLedger is a personal learning project.  
External contributions are not accepted, but the code is publicly available as an example.