# Tecnologias Utilizadas

Este documento descreve as tecnologias, bibliotecas e ferramentas adotadas no desenvolvimento do app **Serene Soul**, bem como as boas práticas de engenharia de software aplicadas ao projeto.



## Flutter

Framework principal para desenvolvimento do app, escolhido por permitir:

- Desenvolvimento **multiplataforma (Android/iOS)** com uma única base de código.
- Excelente performance nativa.
- Ampla comunidade e suporte a pacotes modernos.
- UI responsiva e personalizável com alto controle visual.


## Linguagem

- **Dart**: Linguagem moderna, enxuta e expressiva, com:
  - Suporte a **null safety**;
  - Paradigmas funcional e orientado a objetos;
  - Execução local de lógica de negócio (**DDD client-side**).



## Arquitetura

- Baseada em **DDD (Domain-Driven Design)** adaptado para client offline:
  - `application/`: Casos de uso e contratos entre camadas.
  - `domain/`: Entidades e regras puras de negócio.
  - `infra/`: Implementações de cache, armazenamento, http e utilitários.
  - `main/`: Injeção de dependências e inicialização do app.
  - `presentation/`: Interface do usuário (UI), componentes, hooks e layouts.

- Comunicação **unidirecional** entre camadas.
- Permite funcionamento completo **sem backend remoto** (offline-first).


## 📦 Principais Pacotes

| Pacote                         | Finalidade                                                                |
|--------------------------------|---------------------------------------------------------------------------|
| `riverpod` ou `flutter_bloc`   | Gerenciamento de estado (a definir pela evolução do projeto)              |
| `dio`                          | Requisições HTTP e interceptadores (uso futuro com sincronização)         |
| `isar`, `hive`, ou `objectbox` | Armazenamento local estruturado, persistente e seguro                     |
| `flutter_secure_storage`       | Armazenar dados sensíveis com criptografia (ex: tokens, diários privados) |
| `flutter_local_notifications`  | Notificações locais e lembretes                                           |
| `go_router`                    | Navegação declarativa e tipada                                            |
| `intl`                         | Suporte a localização e formatação de datas                               |
| `equatable`                    | Comparação segura de objetos para blocos ou estados                       |
| `connectivity_plus`            | Verificação do status de internet e ações em modo offline                 |
| `flutter_localizations`        | Suporte à tradução e internacionalização da interface                     |



## 📂 Armazenamento Offline

- O app funciona com modelo **offline-first**, onde os dados são armazenados localmente com:
  - **Isar** (preferência atual): leve, rápido e suportando consultas complexas.
  - Alternativas: **Hive**, **ObjectBox**, ou **WatermelonDB** (via bridge).
- Dados como registros emocionais, frases e conteúdos educativos são salvos e carregados diretamente do dispositivo.
- Planeja-se implementar mecanismo de **sincronização posterior** com backend remoto.



## 🌍 Internacionalização (i18n)

- O app será preparado para múltiplos idiomas desde o início.
- Será utilizado o pacote `flutter_localizations` em conjunto com `intl`.
- Os textos serão organizados em arquivos `.arb` com chaves nomeadas por contexto (ex: `home.title`, `diary.save_button`).
- A tradução será automatizada conforme o idioma do sistema do usuário, com suporte manual futuro.
- Inicialmente, o app será lançado em **Português (pt-BR)** com plano de expansão para **Inglês (en-US)** e **Espanhol (es-ES)**.


## 🧪 Testes

- `flutter_test`: para testes unitários e de widgets.
- `mocktail` ou `mockito`: para mocks de serviços e repositórios.
- `integration_test`: testes de ponta a ponta (fluxo de telas).
- Cobertura de **no mínimo 80% da lógica de negócio**.


## 🎨 Design System

- Visual **calmo e minimalista**, com foco em acessibilidade emocional.
- Paleta neutra (tons de preto, branco e cinza) com ícones flat ilustrativos.
- Fontes com alta legibilidade: **Lato**, **Nunito**, ou similares.
- Elementos visuais reforçam emoções e tornam a navegação leve.



## 🧼 Qualidade e Lint

- `very_good_analysis` ou `flutter_lints` para enforce de boas práticas.
- Aplicação dos princípios de **Clean Code**, SOLID e modularização.
- Nomenclatura padronizada, tipagem segura e código documentado.



## ⚙️ Ferramentas de Suporte

- **Git + GitHub**: versionamento, colaboração e organização.
- **GitHub Wiki**: documentação técnica contínua.
- **GitHub Projects**: acompanhamento de tarefas e progresso.
- **GitHub Actions** (futuro): CI/CD para testes, builds e releases automatizados.



## 🧩 Possibilidades Futuras

- **Firebase Auth**: login com provedores seguros (Google, Apple, etc).
- **Firebase Firestore** ou **Supabase**: backend para sincronização de dados.
- **Push Notifications**: via OneSignal ou Firebase Messaging.
- **ChatBot / IA**: ferramenta de escuta emocional ou interação inteligente.
- **Backup em nuvem**: para preservar dados em caso de reinstalação.
