# 🔍 Requirements Analysis

This section presents the **functional requirements** identified for the **Serene Soul** app, based on the initial discovery process.

The requirements are organized by module, focusing on **deliverability, clarity, and simplicity** for the first version of the app (MVP – Minimum Viable Product).



## ✅ Functional Requirements



### 🔐 Authentication

| Code | Description |
|------|-------------|
| RF01 | The system must allow the user to register using an email and password. |
| RF02 | The system must allow the user to log in using an email and password. |
| RF03 | The system must keep the user session active while the app is installed. |
| RF04 | The system must allow the user to manually log out. |


### 📔 Emotional Diary

| Code | Description |
|------|-------------|
| RF05 | The system must allow the user to register a daily emotional entry. |
| RF06 | The system must offer fields such as: mood, feeling, people involved, weather, meals, health, and activities. |
| RF07 | The system must save records locally, even without an internet connection. |
| RF08 | The system must allow the user to view previous records (filter by date). |



### 🧠 Support Section

| Code | Description |
|------|-------------|
| RF09 | The system must list educational content about depression and anxiety. |
| RF10 | The system must allow offline access to the content. |



### 💬 Inspiration

| Code | Description |
|------|-------------|
| RF11 | The system must display an inspirational quote when the app is opened. |
| RF12 | The system must present a screen with all stored quotes. |



### 📞 Professional Help

| Code | Description |
|------|-------------|
| RF13 | The system must list help channels such as CVV. |
| RF14 | The system must allow the user to call or access the service link. |



### 🌍 Internationalization

| Code | Description |
|------|-------------|
| RF15 | The system must display texts based on the device's language. |
| RF16 | The system must allow adding new languages without changing the app’s structure. |



### ⚙️ Data Management

| Code | Description |
|------|-------------|
| RF17 | The system must store data locally in a secure way. |
| RF18 | The system must work normally without an internet connection. |
| RF19 | The system must allow future synchronization with a backend without requiring structural changes. |



## 🚫 Out of Scope for MVP

- Mood dashboards and analytics.
- Password recovery.
- UI customization.
- Cloud synchronization or online backups.
- Push notifications.



## 📝 Notes

- All requirements were defined with a focus on **simplicity, emotional impact, and privacy**.
- Requirement IDs (RF01, RF02...) can be used for tracking in testing and GitHub Projects.

