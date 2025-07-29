# Desenho Arquitetural

Este documento descreve a arquitetura de software adotada no projeto **Serene Soul**, baseada em **DDD (Domain-Driven Design)**, com foco em organização por responsabilidades, manutenibilidade e funcionamento **offline-first**.


## 🧱 Visão Geral

O app utiliza uma arquitetura baseada em camadas, separando claramente as responsabilidades entre **interface**, **domínio**, **regras de negócio**, **infraestrutura** e **injeção de dependências**.

A comunicação entre as camadas ocorre de forma unidirecional, favorecendo testes e escalabilidade.



## 🧩 Camadas da Arquitetura

UI (presentation) Application (use cases) → Domain (entidades, regras) → Infra (implementações locais) → Main (injeção de dependência)


### 1. `presentation/` – Interface do Usuário

- Contém os widgets, telas (`pages`), `hooks`, `layouts` e `components` reutilizáveis.
- Não contém lógica de negócio.
- Composta por:
  - `pages/`: telas como Diário, Apoio, Login, etc.
  - `hooks/`: lógicas reutilizáveis (ex: useUser, useSync).
  - `components/`: ícones, enums, campos, blocos visuais.
  - `layouts/`: estrutura de telas (scaffold, drawer, etc).



### 2. `application/` – Casos de Uso

- Define os **use cases**: orquestram regras de negócio e acessos aos dados.
- Também define os **protocolos (interfaces)** dos repositórios esperados.
- Exemplo: `SaveEmotionUseCase` chama `IEmotionRepository.save()`.


### 3. `domain/` – Entidades e Regras de Negócio

- Define as **entidades puras** como `User`, `EmotionLog`, `Quote`, etc.
- Contém validações e lógicas centrais do domínio.
- Protocolos para comunicação entre camadas (ex: props de contextos).


### 4. `infra/` – Implementações Técnicas

- Implementa os protocolos definidos em `application`.
- Aqui estarão:
  - `storage/`: uso de Hive, SharedPreferences ou WatermelonDB (alternativa).
  - `http/`: caso haja sincronização com servidor no futuro.
  - `utils/`: funções auxiliares (ex: formatadores, enums).
  - `cache/`: controle de dados temporários ou persistência local.


### 5. `main/` – Injeção de Dependências

- Fábricas de telas, repositórios e casos de uso.
- Inicialização do app.
- Decorações e bindings globais (como reações ao login/logout, eventos de erro, etc).



## 📦 Exemplo de Fluxo Offline

🟢 Usuário preenche o Diário de Emoções →  
🟢 `SaveEmotionUseCase` é chamado →  
🟢 Usa `EmotionRepositoryLocal` (Hive ou SQLite) →  
🟢 Armazena localmente →  
🟢 (Futuramente: sincroniza com backend quando online).

---

## 🧠 Observações

- A arquitetura permite que a **regra de negócio funcione mesmo offline**, com persistência local e comportamento previsível.
- No futuro, um **repositório híbrido** pode ser criado:
  - `EmotionRepositorySync` que tenta salvar no backend e faz fallback para local.
- Essa estrutura também favorece testes em todas as camadas (domínio, usecase, UI isolada).


## 🔌 Comparativo: Flutter Offline vs Backend

| Aspecto                | Backend Tradicional        | Flutter Offline (Dart)     |
|------------------------|----------------------------|----------------------------|
| API REST externa       | Requisições HTTP           | Pode não existir           |
| Banco de dados         | PostgreSQL, Mongo, etc.    | Hive, SQLite, Watermelon   |
| Casos de uso           | No backend                 | No próprio app (Dart)      |
| Autenticação           | JWT, OAuth                 | Local ou Firebase Auth     |
| Entidades              | Compartilhadas via DTOs    | Criadas em Dart (domain)   |

---

## 🧭 Próximos passos

- Definir o(s) pacote(s) ideal(is) para persistência offline: `Hive`, `WatermelonDB` (via plugin), `ObjectBox`, `Isar`.
- Criar os primeiros repositórios com fake data/local para testes de fluxo.
- Considerar sincronização posterior com backend via `supabase`, `firebase` ou REST customizado.
