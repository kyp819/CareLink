# CareLink — Native Android Patient Portal

CareLink is a production-ready, offline-first native Android patient companion application designed to connect patients with clinical services. It consumes the DocFlow REST API backend for secure, role-based scheduling and appointment booking.

## 🔗 Live API Reference
* **Backend API Swagger Documentation:** [https://docflow-p3f1.onrender.com/swagger-ui/index.html](https://docflow-p3f1.onrender.com/swagger-ui/index.html)

---

## 🛠 Tech Stack & Architecture

* **Language:** Java 17
* **Android Architecture:** MVVM (Model-View-ViewModel) + Repository Pattern
* **Dependency Injection:** Dagger Hilt
* **Local Caching (Offline-First):** Room Database (SQLite ORM) with LiveData bindings
* **Networking:** Retrofit 2 + OkHttp 3 + Gson
* **Security:** AES-256-GCM / SIV token encryption via Jetpack `EncryptedSharedPreferences` + OkHttp Header Interceptors
* **UI/UX:** Material Design 3, ViewBinding, BottomNavigationView, SwipeRefreshLayout

---

## ⚙️ Key Architectural Implementations

### 1. Robust State Management (`Resource<T>`)
Every async operation utilizes a custom generic wrapper `Resource<T>` to expose lifecycle states (`LOADING`, `SUCCESS`, `ERROR`) reactively to the View layer, ensuring smooth loading indicators and graceful error alerts for network/business conflicts (e.g. `409 Conflict` on overlapping appointments).

### 2. Offline-First Synchronization Strategy
Repositories fetch schedules and queues from the REST API endpoints using Retrofit and persist them directly inside a transaction using Room DAOs. The View layer subscribes to Room `LiveData` query streams, ensuring the app remains fully functional and displays cached information even when offline.

### 3. Transparent Security Interceptor Chain
Secure endpoints require Bearer JWT authentication. Access tokens are stored inside Jetpack `EncryptedSharedPreferences`. OkHttp's interceptor chain (`AuthInterceptor`) captures outgoing HTTP requests and injects the authorization header dynamically, abstracting security configuration from feature modules.

---

## 📂 Folder Structure

```
com.clinic.patientapp/
├── data/
│   ├── local/          # Room DB, Doctor & Appointment DAOs, Entities
│   ├── model/          # DTO schemas mapping API request/response payloads
│   ├── remote/         # Retrofit ApiService interface & AuthInterceptor
│   └── repository/     # Repositories orchestrating Room cache vs API refresh
├── di/                 # Dagger Hilt modules for Database and Network bindings
├── ui/
│   ├── auth/           # Login & Registration screens
│   ├── main/           # MainActivity container hosting navigation tabs
│   ├── doctors/        # Doctor list view and specialized filtering
│   ├── appointments/   # Upcoming appointments queue & booking scheduler
│   └── profile/        # Patient demographics and profile creation
└── utils/              # TokenManager, Resource wrapper, AppExecutors threads
```

---

## 🚀 Getting Started

1. Clone this repository.
2. Open the project in **Android Studio (Koala or newer)**.
3. The project is configured to target Android SDK 34 and requires JDK 17.
4. Clean and rebuild the project to trigger Hilt's code-generation processor.
5. Run the app on an emulator or physical device.

*Note: The API client is pre-configured to communicate with the live Render backend deployment. If you wish to run a local backend, modify the `BASE_URL` in `com.clinic.patientapp.utils.Constants`.*
