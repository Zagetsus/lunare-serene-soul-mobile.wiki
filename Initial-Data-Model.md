# 🗃️ Initial Data Model

This document presents the initial data structure of the **Serene Soul** app, based on the main flows already outlined in the prototype.

Entities were modeled with a focus on modularity, simplicity, and future scalability.


## 🧍 User (`Users`)

Represents the person using the application.

| Field         | Type          | Description                    |
|---------------|---------------|--------------------------------|
| id            | String (UUID) | Unique identifier              |
| name          | String        | Full name                      |
| email         | String        | Unique email                   |
| passwordHash  | String        | Encrypted password             |
| createdAt     | DateTime      | Account creation date          |
| updatedAt     | DateTime      | Last account update date       |



## 📔 Emotion Log (`EmotionLog`)

Records how the user is feeling on a given day.

| Field         | Type          | Description                                                  |
|---------------|---------------|--------------------------------------------------------------|
| id            | String (UUID) | Unique identifier                                            |
| userId        | String (FK)   | Reference to the user                                        |
| date          | Date          | Date of the entry                                            |
| mood          | Enum          | Overall mood (e.g., Very sad, Sad, Neutral, Happy...)        |
| emotion       | String        | Free description of the feeling                             |
| people        | String        | People involved (free text or tags)                         |
| weather       | String        | Weather (sunny, cloudy...)                                  |
| meal          | String        | Notable meals                                                |
| hobby         | String        | Activities (e.g., movie, walk...)                           |
| health        | String        | Health situation (e.g., medication, appointment, pain)      |
| createdAt     | DateTime      | Date of creation                                             |



## 🧠 Support Content (`SupportContent`)

Represents educational texts about depression, anxiety, tips, and symptoms.

| Field        | Type          | Description                               |
|--------------|---------------|-------------------------------------------|
| id           | String (UUID) | Unique identifier                         |
| type         | Enum          | Type: `DEPRESSION`, `ANXIETY`, or `TIP`   |
| title        | String        | Title of the content                      |
| description  | Text          | Explanatory text                          |
| createdAt    | DateTime      | Date of inclusion in the system           |



## 💬 Inspirational Quotes (`InspirationQuote`)

Quotes displayed on the home screen and the "Inspire" tab.

| Field       | Type          | Description              |
|-------------|---------------|--------------------------|
| id          | String (UUID) | Unique identifier        |
| text        | String        | Quote text               |
| author      | String        | (Optional) Quote author  |
| createdAt   | DateTime      | Creation date            |



## 📞 Help Resources (`HelpResource`)

Represents help resources such as suicide prevention lines (e.g., CVV).

| Field       | Type          | Description                          |
|-------------|---------------|--------------------------------------|
| id          | String (UUID) | Unique identifier                    |
| name        | String        | Institution name (e.g., CVV)         |
| description | Text          | Short description                    |
| phone       | String        | Contact phone number                 |
| link        | String        | Link to chat or website              |
| createdAt   | DateTime      | Date of inclusion                    |



## 📊 Enum: Mood (Emotional State)

- `VERY_SAD` 😫  
- `SAD` 😢  
- `NEUTRAL` 😐  
- `HAPPY` 🙂  
- `VERY_HAPPY` 😄  



## 💡 Notes

- Diary data can be saved **offline first** and later synchronized with a backend.
- Fields like `emotion`, `people`, `meal`, etc., are initially free-form but can be normalized later for filters and dashboards.
- Using standardized enums facilitates visualization and analysis (e.g., weekly mood averages).
