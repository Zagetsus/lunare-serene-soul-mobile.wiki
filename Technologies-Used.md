# Technologies Used

This document outlines the technologies, libraries, and tools adopted in the development of the **Serene Soul** app, as well as the software engineering best practices applied to the project.



## Flutter

The main framework used for app development, chosen for its:

- **Cross-platform development** (Android/iOS) with a single codebase;
- Excellent native performance;
- Large community and modern package support;
- Responsive and customizable UI with high visual control.



## Language

- **Dart**: A modern, concise, and expressive language that offers:
  - **Null safety** support;
  - Functional and object-oriented paradigms;
  - Local execution of business logic (**client-side DDD**).



## Architecture

- Based on **DDD (Domain-Driven Design)** adapted for offline client apps:
  - `application/`: Use cases and layer contracts;
  - `domain/`: Entities and pure business rules;
  - `infra/`: Implementations for cache, storage, http, and utilities;
  - `main/`: Dependency injection and app initialization;
  - `presentation/`: UI, components, hooks, and layouts.

- **Unidirectional communication** between layers;
- Fully functional **offline-first** (no remote backend required).



## 📦 Key Packages

| Package                        | Purpose                                                                 |
|--------------------------------|-------------------------------------------------------------------------|
| `riverpod` or `flutter_bloc`   | State management (to be defined as project evolves)                    |
| `dio`                          | HTTP requests and interceptors (future use for synchronization)        |
| `isar`, `hive`, or `objectbox` | Structured, persistent, and secure local storage                       |
| `flutter_secure_storage`       | Encrypted storage for sensitive data (e.g., tokens, private journals)  |
| `flutter_local_notifications`  | Local notifications and reminders                                      |
| `go_router`                    | Declarative and strongly typed navigation                              |
| `intl`                         | Localization and date formatting support                               |
| `equatable`                    | Safe object comparison for blocs or states                             |
| `connectivity_plus`            | Internet status checking and offline handling                          |
| `flutter_localizations`        | UI translation and internationalization support                        |



## 📂 Offline Storage

- The app follows an **offline-first** model, storing data locally with:
  - **Isar** (currently preferred): lightweight, fast, and supports complex queries;
  - Alternatives: **Hive**, **ObjectBox**, or **WatermelonDB** (via bridge);
- Data such as emotional records, inspirational quotes, and educational content is saved and loaded directly from the device;
- Future plans include implementing **backend data synchronization**.



## 🌍 Internationalization (i18n)

- The app will support multiple languages from the start;
- Uses `flutter_localizations` with `intl`;
- Texts will be organized in `.arb` files with context-based keys (e.g., `home.title`, `diary.save_button`);
- Translations will be automatically applied based on the system language, with future support for manual selection;
- Initially launched in **Portuguese (pt-BR)** with plans to expand to **English (en-US)** and **Spanish (es-ES)**.



## 🧪 Testing

- `flutter_test`: for unit and widget tests;
- `mocktail` or `mockito`: for mocking services and repositories;
- `integration_test`: for end-to-end screen flow testing;
- Targeting **at least 80% business logic coverage**.



## 🎨 Design System

- **Calm and minimalist** visuals, focusing on emotional accessibility;
- Neutral color palette (black, white, and gray tones) with illustrative flat icons;
- Highly readable fonts: **Lato**, **Nunito**, or similar;
- Visual elements reinforce emotional cues and ensure a smooth navigation experience.



## 🧼 Quality and Linting

- `very_good_analysis` or `flutter_lints` to enforce best practices;
- Adherence to **Clean Code**, SOLID principles, and modular design;
- Standardized naming, strong typing, and well-documented code.



## ⚙️ Supporting Tools

- **Git + GitHub**: for version control, collaboration, and organization;
- **GitHub Wiki**: for continuous technical documentation;
- **GitHub Projects**: for task tracking and progress monitoring;
- **GitHub Actions** (future): CI/CD for tests, builds, and automated releases.



## 🧩 Future Possibilities

- **Firebase Auth**: login with secure providers (Google, Apple, etc.);
- **Firebase Firestore** or **Supabase**: backend for data synchronization;
- **Push Notifications**: via OneSignal or Firebase Messaging;
- **ChatBot / AI**: for emotional listening or intelligent interaction;
- **Cloud Backup**: to preserve user data after reinstallations.
