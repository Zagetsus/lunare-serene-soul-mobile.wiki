# 🗃️ Modelo Inicial de Dados

Este documento apresenta a estrutura inicial de dados do app **Serene Soul**, com base nos fluxos principais já desenhados no protótipo.

As entidades foram modeladas com foco em modularidade, simplicidade e possibilidade de expansão futura.



## 🧍 Usuário (`users`)

Representa a pessoa usuária do aplicativo.

| Campo          | Tipo         | Descrição                         |
|----------------|--------------|-----------------------------------|
| id             | String (UUID) | Identificador único               |
| name           | String        | Nome completo                     |
| email          | String        | E-mail único                      |
| passwordHash   | String        | Senha criptografada               |
| createdAt      | DateTime      | Data de criação da conta          |
| updatedAt      | DateTime      | Última atualização da conta       |



## 📔 Diário de Emoções (`emotion_log`)

Registra como o usuário está se sentindo em um determinado dia.

| Campo          | Tipo          | Descrição                                                  |
|----------------|---------------|------------------------------------------------------------|
| id             | String (UUID) | Identificador único                                        |
| userId         | String (FK)   | Referência ao usuário                                      |
| date           | Date          | Data do registro                                           |
| mood           | Enum          | Emoção geral (ex: Muito triste, Triste, Neutro, Feliz...) |
| emotion        | String        | Descrição livre sobre o sentimento                         |
| people         | String        | Pessoas envolvidas (texto livre ou tags)                   |
| weather        | String        | Tempo (ensolarado, nublado...)                             |
| meal           | String        | Refeições marcantes                                         |
| hobby          | String        | Atividades realizadas (ex: filme, caminhada...)            |
| health         | String        | Situação de saúde (ex: remédio, consulta, dor)             |
| createdAt      | DateTime      | Data de criação                                            |



## 🧠 Conteúdo de Apoio (`support_content`)

Representa os textos educativos sobre depressão, ansiedade, dicas e sintomas.

| Campo        | Tipo          | Descrição                            |
|--------------|---------------|----------------------------------------|
| id           | String (UUID) | Identificador único                    |
| type         | Enum          | Tipo: `DEPRESSION`, `ANXIETY` ou `TIP` |
| title        | String        | Título do conteúdo                     |
| description  | Text          | Texto explicativo                      |
| createdAt    | DateTime      | Data de inclusão no sistema            |



## 💬 Frases Inspiradoras (`inspiration_quote`)

Frases para exibir na tela inicial e na aba "Inspira".

| Campo       | Tipo          | Descrição               |
|-------------|---------------|-------------------------|
| id          | String (UUID) | Identificador único     |
| text        | String        | Texto da frase          |
| author      | String        | (opcional) Autor da frase |
| createdAt   | DateTime      | Data de criação         |



## 📞 Canal de Ajuda (`help_resource`)

Representa recursos de ajuda como o CVV.

| Campo       | Tipo          | Descrição                       |
|-------------|---------------|---------------------------------|
| id          | String (UUID) | Identificador único             |
| name        | String        | Nome da instituição (ex: CVV)   |
| description | Text          | Descrição resumida              |
| phone       | String        | Telefone de contato             |
| link        | String        | Link para chat ou site          |
| createdAt   | DateTime      | Data de inclusão                |



## 📊 Enum: Mood (Estado Emocional)

- `VERY_SAD` 😫  
- `SAD` 😢  
- `NEUTRAL` 😐  
- `HAPPY` 🙂  
- `VERY_HAPPY` 😄  

---

## 💡 Observações

- Os dados do diário podem ser salvos **offline** primeiro e sincronizados com backend futuramente.
- Campos como `emotion`, `people`, `meal` etc. são inicialmente livres, mas podem ser normalizados para filtros e dashboards no futuro.
- O uso de enums padronizados facilita visualização e análise (ex: média de humor semanal).


