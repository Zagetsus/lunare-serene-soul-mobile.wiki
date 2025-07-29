# 🧱 Architectural Design

This document describes the software architecture adopted for the **Serene Soul** project, based on **DDD (Domain-Driven Design)**, with a focus on responsibility separation, maintainability, and **offline-first** operation.



## 🧱 Overview

The app uses a layered architecture, clearly separating responsibilities between **interface**, **domain**, **business rules**, **infrastructure**, and **dependency injection**.

Communication between layers is unidirectional, promoting testability and scalability.



## 🧩 Architecture Layers

UI (presentation) → Application (use cases) → Domain (entities, rules) → Infra (local implementations) → Main (dependency injection)


### 1. `presentation/` – User Interface

- Contains widgets, screens (`pages`), `hooks`, `layouts`, and reusable `components`.
- Does **not** contain business logic.
- Includes:
  - `pages/`: screens like Diary, Support, Login, etc.
  - `hooks/`: reusable logic (e.g., useUser, useSync).
  - `components/`: icons, enums, fields, visual blocks.
  - `layouts/`: screen structures (scaffold, drawer, etc).



### 2. `application/` – Use Cases

- Defines the **use cases**: orchestrate domain rules and data access.
- Also defines the expected **repository protocols (interfaces)**.
- Example: `SaveEmotionUseCase` calls `IEmotionRepository.save()`.



### 3. `domain/` – Entities and Business Rules

- Defines **pure entities** like `User`, `EmotionLog`, `Quote`, etc.
- Contains validations and core domain logic.
- Protocols for cross-layer communication (e.g., context props).



### 4. `infra/` – Technical Implementations

- Implements protocols defined in `application`.
- Includes:
  - `storage/`: Hive, SharedPreferences or WatermelonDB usage.
  - `http/`: future use for server synchronization.
  - `utils/`: helper functions (e.g., formatters, enums).
  - `cache/`: temporary data control or local persistence.



### 5. `main/` – Dependency Injection

- Factories for screens, repositories, and use cases.
- App initialization.
- Global bindings and decorators (e.g., login/logout reactions, error events).



## 📦 Example Offline Flow

🟢 User fills out the Emotion Diary →  
🟢 `SaveEmotionUseCase` is called →  
🟢 Uses `EmotionRepositoryLocal` (Hive or SQLite) →  
🟢 Saves locally →  
🟢 (Future: syncs with backend when online)



## 🧠 Notes

- This architecture ensures that **business logic works offline**, with local persistence and predictable behavior.
- In the future, a **hybrid repository** can be created:
  - `EmotionRepositorySync`, which tries to save remotely and falls back to local.
- The structure also favors **testing in all layers** (domain, use case, isolated UI).



## 🔌 Comparison: Flutter Offline vs Backend

| Aspect                  | Traditional Backend          | Flutter Offline (Dart)     |
|-------------------------|------------------------------|----------------------------|
| External REST API       | HTTP requests                | Might not exist            |
| Database                | PostgreSQL, Mongo, etc.      | Hive, SQLite, Watermelon   |
| Use cases               | On the backend               | On the app (Dart)          |
| Authentication          | JWT, OAuth                   | Local or Firebase Auth     |
| Entities                | Shared via DTOs              | Created in Dart (domain)   |



## 🧭 Next Steps

- Define the best offline persistence package: `Hive`, `WatermelonDB` (via plugin), `ObjectBox`, `Isar`.
- Create initial local/fake repositories to test flows.
- Consider future synchronization with backend via `supabase`, `firebase`, or custom REST APIs.
