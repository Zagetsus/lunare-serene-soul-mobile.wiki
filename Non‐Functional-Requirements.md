# Requisitos Não Funcionais

Esta seção apresenta os requisitos não funcionais do app **Serene Soul**, que definem padrões de qualidade, segurança, desempenho e usabilidade da aplicação.



## ⚡ Performance

- O tempo médio de carregamento das telas principais deve ser inferior a **1,5 segundos**.
- O app deve rodar de forma fluida em dispositivos com pelo menos **2GB de RAM** (Android/iOS).
- O tamanho final do APK/IPA não deve ultrapassar **50MB**, evitando dependências desnecessárias.
- Operações locais como salvar ou consultar dados devem ocorrer em **menos de 200ms**.



## 🔐 Segurança

- As senhas dos usuários devem ser criptografadas com **algoritmo de hash seguro** (ex: bcrypt ou equivalente).
- As informações sensíveis (como registros do diário) não devem ser armazenadas localmente sem criptografia.
- O app deve garantir **login seguro via HTTPS**, mesmo que utilize autenticação local.
- O código-fonte não deve expor **chaves de API**, tokens ou dados sensíveis no client.



## 🧠 Usabilidade

- Interface minimalista, intuitiva e com contraste adequado para pessoas com dificuldade visual.
- Os botões devem ter **tamanho mínimo de toque (48x48dp)**.
- Textos com alta legibilidade: fontes claras, espaçamento adequado e hierarquia visual.
- Deve haver feedback visual e sonoro (opcional) para ações do usuário.



## 🌐 Conectividade e Funcionalidade Offline

- O app será desenvolvido com foco **offline-first**: o usuário poderá utilizar funcionalidades principais sem conexão.
- O **Diário de Emoções**, frases e conteúdos salvos devem estar disponíveis offline.
- Quando houver conexão, os dados devem ser sincronizados automaticamente (futuramente).
- O app deve detectar ausência de internet e exibir mensagens claras, evitando falhas silenciosas.
- Dados locais serão armazenados com persistência segura usando **Hive**, **WatermelonDB**, **Isar** ou outro banco local apropriado.
- Deve existir política de fallback em casos de erro na sincronização.



## 📱 Compatibilidade

- Compatível com:
  - Android 8.0 (API 26) ou superior
  - iOS 13 ou superior
- Deve funcionar bem em celulares e tablets, com layouts responsivos.
- Comportamento consistente mesmo em modo de economia de bateria.



## 🔁 Manutenibilidade

- O projeto seguirá arquitetura em **DDD** com separação clara de camadas (UI, application, domain, infra).
- Código organizado de forma modular e reutilizável.
- Testes automatizados devem cobrir no mínimo **80% da lógica de negócio**.
- O app deve permitir **evolução fácil** de funcionalidades como sincronização futura, notificações, etc.



## 📊 Monitoramento e Logs (futuro)

- Deve ser possível capturar erros e eventos inesperados com ferramenta de observabilidade (ex: **Firebase Crashlytics**, **Sentry**).
- Os logs locais devem ser gerados apenas em modo debug, com opção de limpeza programada.
- Logs devem **nunca incluir dados sensíveis do usuário**.
