# 🛠 Tecnologias Utilizadas

Este documento descreve as tecnologias, bibliotecas e ferramentas adotadas no desenvolvimento do app **Serene Soul**, bem como as boas práticas de engenharia de software aplicadas ao projeto.


## 📱 Flutter

Framework principal para desenvolvimento do app, escolhido por permitir:

- Desenvolvimento **multiplataforma (Android/iOS)** com uma única base de código.
- Excelente performance nativa.
- Comunidade ativa e vasta gama de pacotes.
- UI moderna e responsiva.


## 🔣 Linguagem

- **Dart**: linguagem moderna e enxuta utilizada pelo Flutter, com suporte a orientação a objetos, null safety e programação funcional.


## 📁 Arquitetura

- **DDD (Domain-Driven Design)**: estrutura modularizada com separação clara de responsabilidades:
  - `application`: casos de uso e protocolos
  - `domain`: regras de negócio e entidades
  - `infra`: serviços de cache, rede, utilitários
  - `main`: injeção de dependências
  - `presentation`: UI, layouts, hooks e páginas


## 🧰 Principais Pacotes

| Pacote | Finalidade |
|--------|------------|
| `flutter_bloc` ou `riverpod` | Gerenciamento de estado (a definir conforme evolução) |
| `dio` | Requisições HTTP com interceptadores |
| `hive` ou `shared_preferences` | Armazenamento local (offline) |
| `flutter_secure_storage` | Armazenar dados sensíveis (ex: token, diário offline criptografado) |
| `flutter_local_notifications` | Notificações locais e lembretes |
| `firebase_crashlytics` (futuro) | Monitoramento e logs de erro |
| `go_router` | Navegação declarativa moderna |
| `intl` | Suporte à internacionalização e formatação de datas |
| `equatable` | Comparações seguras de objetos (em states/events) |

---

## 🧪 Testes

- `flutter_test`: para testes unitários e de widget.
- `mockito` ou `mocktail`: para mocks de dependências.
- `integration_test`: para testes de fluxo de tela.

---

## 🎨 Design System

- Estilo visual minimalista e calmo (preto, branco e cinza).
- Ícones ilustrativos vetoriais (estilo flat line).
- Tipografia clara (preferência por fontes Google Fonts como `Nunito` ou `Lato`).
- Emojis e ilustrações auxiliam no reconhecimento emocional.


## 🧼 Qualidade e Lint

- `very_good_analysis` ou `flutter_lints` para enforce de boas práticas.
- Padrões de código alinhados ao Clean Code.
- Diretórios organizados por domínio e responsabilidade.


## ⚙️ Ferramentas Adicionais

- Git + GitHub com GitHub Wiki para documentação.
- GitHub Projects ou Issues para rastrear tarefas e progresso.
- GitHub Actions (futuro): pipeline CI/CD para build, testes e deploy.


## 🧩 Possibilidades Futuras

- Firebase Auth para autenticação.
- Firebase Cloud Firestore para sync de dados e escalabilidade.
- Notificações push (OneSignal ou Firebase Messaging).
- Integração com IA ou ChatBot para escuta ativa no app.
