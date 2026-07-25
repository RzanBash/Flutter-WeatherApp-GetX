
---

# 🌤️ Weather App — GetX & Flutter

A lightweight Flutter mobile application designed to fetch and display real-time weather data and atmospheric conditions using **WeatherAPI**.

> 🎯 **Project Purpose:** Built as a university assignment to demonstrate REST API integration, reactive state management with GetX, and multi-screen navigation in Flutter.

---

### ⚡ Key Features

* 🎯 **Smooth Search:** Instant weather search for any city worldwide.
* 🌡️ **Comprehensive Metrics:** Temperature in both Celsius ($^\circ\text{C}$) and Fahrenheit ($^\circ\text{F}$), humidity, wind speed, visibility, and UV index.
* 📍 **Location Insights:** Local time, timezone, country, and region details.
* 🎨 **Adaptive UI:** Dynamic background colors that adjust based on current temperatures.
* 🛡️ **Robust Error Handling:** Clear feedback for invalid city names or network issues.

---

### 📸 Screenshots

|<img src="UI_pic/search.png" width="200" alt="Search Screen" /> | <img src="UI_pic/detalis_1.png" width="200" alt="Weather Details" /> | <img src="UI_pic/info.png" width="200" alt="City Info" /> |
| :---: | :---: | :---: |
| **Search Screen** | **Weather Details** | **City Info** |
---

### 🗺️ App Views

1. **`SearchScreen`** $\leftarrow$ Search bar + quick-selection chips for popular cities.
2. **`DetailsScreen`** $\leftarrow$ Main weather dashboard displaying key atmospheric metrics.
3. **`InfoScreen`** $\leftarrow$ Location metadata, timezone, and local timestamp.

---

### 🛠️ Tech Stack & Dependencies

* **UI Framework:** Flutter
* **State Management & Routing:** `get`
* **HTTP Requests:** `http`
* **Date & Time Formatting:** `intl`
* **Data Source:** WeatherAPI.com

---

### 📁 Folder Hierarchy

* 📄 `lib/main.dart` — App entry point, route definitions, and `GetMaterialApp` configuration.
* 📦 `lib/models/weather_model.dart` — Data class mapping incoming JSON API responses.
* 🎮 `lib/controllers/weather_controller.dart` — Business logic, API calls, and reactive state (`Rx`).
* 🔗 `lib/bindings/weather_binding.dart` — Dependency injection binding controllers to views.
* 🖥️ `lib/views/` — Application screens (`search_screen`, `details_screen`, `info_screen`).

---

### 👤 Development Roles & Contributions

#### 🛠️ Project Lead & Backend Developer

Responsible for the core logic, data layer, and API integration of the app:

* Set up the overall project architecture, folder structure, and GetX routing.
* Built `WeatherModel` and wrote the `fromJson()` method to parse API responses.
* Developed `WeatherController` including the API call, error handling, and all state observables (`isLoading`, `errorMessage`, `weather`).
* Configured `WeatherBinding` for GetX dependency injection.
* Built the Search Screen UI including the search field, button, error display, and popular cities chips.

**Files Developed:**

* `lib/main.dart`
* `lib/models/weather_model.dart`
* `lib/controllers/weather_controller.dart`
* `lib/bindings/weather_binding.dart`
* `lib/views/search_screen.dart`

---

### 🚀 Quick Start Guide

```bash
# 1. Clone the repository
git clone https://github.com/RzanBash/weather-app.git

# 2. Navigate to the project folder
cd weather-app

# 3. Add your WeatherAPI key inside lib/controllers/weather_controller.dart
static const String _apiKey = 'YOUR_API_KEY_HERE';

# 4. Install dependencies and run
flutter pub get
flutter run

```
