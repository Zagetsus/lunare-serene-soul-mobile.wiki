# Non-Functional Requirements

This section presents the non-functional requirements of the **Serene Soul** app, which define standards for quality, security, performance, and usability of the application.



## ⚡ Performance

* The average loading time of the main screens must be under **1.5 seconds**.
* The app must run smoothly on devices with at least **2GB of RAM** (Android/iOS).
* The final APK/IPA size must not exceed **50MB**, avoiding unnecessary dependencies.
* Local operations such as saving or retrieving data must occur in **under 200ms**.



## 🔐 Security

* User passwords must be encrypted using a **secure hash algorithm** (e.g., bcrypt or equivalent).
* Sensitive information (such as journal entries) must not be stored locally without encryption.
* The app must ensure **secure login via HTTPS**, even when using local authentication.
* The source code must not expose **API keys**, tokens, or sensitive data on the client side.



## 🧠 Usability

* Minimalist and intuitive interface with appropriate contrast for users with visual impairments.
* Buttons must have a **minimum touch size of 48x48dp**.
* Highly readable text: clear fonts, proper spacing, and visual hierarchy.
* Visual and (optional) sound feedback should be provided for user actions.



## 🌐 Connectivity and Offline Functionality

* The app will follow an **offline-first** approach: users will be able to access main features without an internet connection.
* The **Emotion Journal**, inspirational quotes, and saved content must be available offline.
* When online, data should be synchronized automatically (in future versions).
* The app must detect lack of internet connection and display clear messages, avoiding silent failures.
* Local data will be securely persisted using **Hive**, **WatermelonDB**, **Isar**, or another suitable local database.
* A fallback policy must exist for synchronization errors.



## 📱 Compatibility

* Compatible with:

  * Android 8.0 (API 26) or higher
  * iOS 13 or higher
* Must work well on both phones and tablets, with responsive layouts.
* Consistent behavior even in battery saver mode.



## 🔁 Maintainability

* The project will follow a **DDD architecture** with clear separation of layers (UI, application, domain, infra).
* Code must be modular and reusable.
* Automated tests must cover at least **80% of the business logic**.
* The app must allow **easy evolution** of features like future synchronization, notifications, etc.


## 📊 Monitoring and Logging (future)

* It must be possible to capture errors and unexpected events using observability tools (e.g., **Firebase Crashlytics**, **Sentry**).
* Local logs should only be generated in debug mode, with a scheduled cleanup option.
* Logs must **never include sensitive user data**.

