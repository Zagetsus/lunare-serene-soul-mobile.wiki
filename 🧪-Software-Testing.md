# 🧪 Software Testing

This section describes the testing strategy used in the **Serene Soul** app, covering the types of tests applied, tools used, and best practices for ensuring the app’s quality and reliability.



## 🎯 Purpose of Testing

The goal is to ensure that all functionalities:

- Work properly under normal and edge-case conditions.
- Are resilient to failures (e.g., no internet connection, incomplete data).
- Have automated coverage wherever possible.
- Can be tested in isolation, following DDD principles.



## 🧪 Types of Tests Applied

### ✅ Unit Tests
- Focus on **entities**, **use cases**, and **business rules**.
- Applied to the `domain/` and `application/` layers.
- Example: test if `SaveEmotionUseCase` correctly saves a journal entry.

### ✅ Widget Tests
- Tests for isolated UI components.
- Ensure UI reacts properly to user input.
- Example: the "Save" button should be disabled when fields are empty.

### ✅ Integration Tests
- Validate **full flows** (e.g., navigate > fill out form > save entry).
- Executed using `integration_test` and organized by feature.

### ✅ Manual Testing (temporary)
- Performed during the early prototype and internal review phases.
- Validate UX, navigation, and accessibility.



## 🧰 Tools Used

| Tool                  | Purpose |
|-----------------------|---------|
| `flutter_test`        | Unit and widget testing framework |
| `mocktail` or `mockito` | Mock dependencies and repositories |
| `integration_test`    | Integration and navigation tests |
| `very_good_analysis`  | Linter and code quality enforcement |
| `coverage`            | Code coverage analysis |



## 🧬 Test Directory Structure

```
test/
├── application/
│ └── usecases/
├── domain/
│ └── entities/
├── infra/
│ └── adapters/
├── presentation/
│ └── widgets/
└── integration/
└── flows/
```


## 🎯 Coverage Goals

- **80% or more** code coverage in:
  - `domain/` layer (entities, enums, business logic)
  - `application/` layer (use cases)
- Test coverage should include:
  - Main use cases
  - Validation logic
  - Essential UI components (buttons, forms, key screens)



## 🚦 CI/CD (future)

- Tests will be run automatically through **GitHub Actions**:
  - After every push
  - On pull requests to main branches
  - During production build



## 📝 Final Notes

Testing is a fundamental part of the **Serene Soul** implementation, ensuring the app is robust, trustworthy, and can evolve safely.  
All layers in the architecture are designed to be **easily testable in isolation**, respecting the principle of separation of concerns.

