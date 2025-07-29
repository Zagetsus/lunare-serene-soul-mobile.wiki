# 📋 Requisitos Não Funcionais

Esta seção apresenta os requisitos não funcionais do app **Serene Soul**, que definem padrões de qualidade, segurança, desempenho e usabilidade da aplicação.


## ⚡ Performance

- O tempo médio de carregamento das telas principais deve ser inferior a **1,5 segundos**.
- O app deve rodar de forma fluida em dispositivos com pelo menos **2GB de RAM** (Android/iOS).
- O tamanho final do APK/IPA não deve ultrapassar **50MB**, evitando dependências desnecessárias.


## 🔐 Segurança

- As senhas dos usuários devem ser criptografadas com **algoritmo de hash seguro** (ex: bcrypt ou equivalente).
- As informações sensíveis não devem ser armazenadas localmente sem criptografia (ex: dados do diário).
- O app deve garantir **login seguro via HTTPS**.
- O código não deve expor **chaves de API** ou segredos no client.


## 🧠 Usabilidade

- Interface minimalista, intuitiva e com contraste adequado para pessoas com dificuldade visual.
- Os botões devem ter **tamanho mínimo de toque (48x48dp)**.
- Todo texto deve seguir regras de legibilidade, utilizando fonte adequada (sans-serif) e espaçamento confortável.
- Feedback visual para interações (toques, envios, erros, etc).


## 🌐 Conectividade e Offline

- Algumas funcionalidades devem funcionar em modo offline, como o **Diário de Emoções** (armazenando localmente e sincronizando depois).
- O app deve **detectar ausência de conexão** e informar o usuário de forma amigável.


## 📱 Compatibilidade

- Compatível com:
  - Android 8.0 (API 26) ou superior
  - iOS 13 ou superior
- Adaptável para diferentes tamanhos de tela, incluindo tablets e celulares.



## 🔁 Manutenibilidade

- O código deve seguir padrões de Clean Code e DDD.
- Testes automatizados devem cobrir **no mínimo 80%** da lógica de negócio.
- Estrutura modularizada por responsabilidade para facilitar refatorações.



## 📊 Monitoramento e Logs (futuro)

- Deve ser possível capturar erros e comportamentos inesperados com alguma ferramenta de logging (ex: Sentry, Firebase Crashlytics).
- Implementar logs técnicos para debug em produção (em arquivos locais, com política de limpeza).

