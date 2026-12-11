# 📰 Akhbar — Flutter News App

**Akhbar** is a Flutter-based news application that helps users explore the latest news from different categories and sources. It provides a clean interface for browsing articles, searching for news, and reading article details, with support for both Arabic and English.

## ✨ Features

- **Browse News Categories:** Explore news across General, Business, Sports, Technology, Entertainment, Health, and Science.
- **News Sources:** Discover available news sources based on the selected category.
- **Latest Headlines:** Fetch and display news articles from the selected source.
- **Search News:** Search for articles using keywords.
- **Article Details:** View article information and open the original article through the external browser.
- **Localization:** Support for Arabic and English languages.
- **State Management:** Handle loading, success, and error states using Cubit.
- **Local Storage:** Use Hive for local data storage.
- **Theming:** Organized application theme and reusable styling.

## 🛠️ Tech Stack

| Technology                    | Purpose                                |
| ----------------------------- | -------------------------------------- |
| Flutter & Dart                | Cross-platform application development |
| Dio                           | HTTP requests and API integration      |
| Flutter Bloc / Cubit          | State management                       |
| Equatable                     | State equality and comparison          |
| Hive                          | Local data storage                     |
| Easy Localization             | Arabic and English localization        |
| Flutter Localizations & Intl  | Localization and date formatting       |
| URL Launcher                  | Opening article links in the browser   |
| Build Runner & Hive Generator | Code generation                        |

## 🏗️ Architecture

The project follows a feature-based structure with separated architectural layers to keep responsibilities organized and make the code easier to maintain.
```
lib/
├── core/
│   ├── api/
│   ├── theme/
│   └── ...
│
├── features/
│   └── news/
│       ├── data/
│       │   ├── models/
│       │   └── repositories/
│       │
│       ├── domain/
│       │   ├── repositories/
│       │   └── use_cases/
│       │
│       └── presentation/
│           ├── cubit/
│           ├── screens/
│           └── widgets/
│
└── main.dart
```

### Data Flow
```
API (Dio)
   ↓
Data Source / API Manager
   ↓
Repository Implementation
   ↓
Domain Repository
   ↓
Use Cases
   ↓
Cubit
   ↓
UI
```
## 📸 Screenshots

| Drawer & Settings | Home & Categories |
|:---:|:---:|
| ![Drawer](screenshots/01-drawer-settings.jpg) | ![Home](screenshots/02-home-categories.jpg) |

| News Feed | News Details |
|:---:|:---:|
| ![News Feed](screenshots/03-news-feed.jpg) | ![News Details](screenshots/04-news-details.jpg) |

### Arabic & Dark Mode

![Arabic & Dark Mode](screenshots/05-arabic-dark-mode.jpg)


## 🚀 Getting Started

### Prerequisites

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- An Android/iOS emulator or physical device
- A valid News API key

### Installation

1. Clone the repository:
```
git clone https://github.com/IbrahemA99/akhbar.git
```

2. Navigate to the project directory:
```
cd akhbar
```

3. Install dependencies:
```
flutter pub get
```

4. Configure your News API key in the project's API configuration.
5. Run the application:
```
flutter run
```

## 📚 What I Learned

Through building Akhbar, I gained practical experience in:

- Integrating REST APIs and handling asynchronous operations.
- Structuring a Flutter application using feature-based architecture.
- Managing application state with Cubit.
- Separating business logic from the presentation layer.
- Working with local data storage using Hive.
- Implementing localization for multiple languages.
- Handling API loading and error states.
- Building reusable widgets and maintaining a consistent application theme.

## 👨‍💻 Author

**Ibrahim Ahmed**

- GitHub: [IbrahemA99](https://github.com/IbrahemA99)
- Project: [Akhbar](https://github.com/IbrahemA99/akhbar)

---

If you find this project useful, feel free to ⭐ the repository! 
