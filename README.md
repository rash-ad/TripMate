<div align="center">

<img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
<img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" />
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />

<br/><br/>

# 🌍 TripMate

### *Plan Smarter. Travel Better.*

A smart Flutter mobile application that generates optimized travel itineraries based on your time, budget, and preferences — so you never miss a place or bust your budget.

<br/>

![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Android-brightgreen?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20Development-orange?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-blue?style=flat-square)

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [System Architecture](#-system-architecture)
- [Database Design](#-database-design)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [API Endpoints](#-api-endpoints)
- [Screens](#-screens)
- [Development Roadmap](#-development-roadmap)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 About

Many travelers face a common problem — they miss important places, waste time with poor planning, or end up blowing their budget. **TripMate** solves this.

TripMate is a full-stack mobile application that helps users:

- 📍 Discover and select tourist destinations
- 📅 Auto-generate daily travel schedules
- 🗺️ Optimize routes (nearest-first algorithm)
- 💰 Track and estimate trip costs in real-time

Whether you're a solo backpacker or a family traveler, TripMate takes care of the logistics so you can focus on the experience.

---

## ✨ Features

### 👤 User Management
- Secure user registration and login
- Session-based authentication
- Profile management

### 🗺️ Trip Management
- Create and manage multiple trips
- Select destinations from a curated list
- Set travel dates and budget
- View and edit trips at any time

### 📍 Place Selection
- Browse recommended places per destination
- Add or remove places from your itinerary
- View travel distance and estimated time between locations

### 🤖 Smart Planner
- **Auto-generate** a daily schedule based on selected places
- **Route optimization** — visits nearest locations first to minimize travel time
- **Conflict avoidance** — no overlapping time slots

### 💸 Budget Management
- Estimate total trip cost (entry fees + travel)
- Track expenses against your set budget
- Get alerts when nearing budget limits

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Mobile Frontend | Flutter (Dart) |
| Backend | Java (Spring Boot) |
| Database | MySQL |
| API Communication | REST APIs (HTTP / Dio) |
| Target Platform | Android |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────┐
│         Flutter Mobile App           │
│  (UI Layer — Dart / Flutter Widgets) │
└────────────────┬────────────────────┘
                 │ HTTP / Dio (REST)
                 ▼
┌─────────────────────────────────────┐
│       Spring Boot Backend            │
│   (Controllers → Services → Repos)  │
└────────────────┬────────────────────┘
                 │ JDBC / JPA
                 ▼
┌─────────────────────────────────────┐
│            MySQL Database            │
│  (Users, Trips, Places, Itinerary)  │
└─────────────────────────────────────┘
```

---

## 🗄️ Database Design

### `Users`
| Column | Type | Description |
|--------|------|-------------|
| `user_id` | INT (PK) | Unique user identifier |
| `name` | VARCHAR | Full name |
| `email` | VARCHAR | Email address (unique) |
| `password` | VARCHAR | Hashed password |

### `Trips`
| Column | Type | Description |
|--------|------|-------------|
| `trip_id` | INT (PK) | Unique trip identifier |
| `user_id` | INT (FK) | References Users |
| `destination` | VARCHAR | Trip destination name |
| `start_date` | DATE | Trip start date |
| `end_date` | DATE | Trip end date |
| `budget` | DECIMAL | Total planned budget |

### `Places`
| Column | Type | Description |
|--------|------|-------------|
| `place_id` | INT (PK) | Unique place identifier |
| `name` | VARCHAR | Place name |
| `location` | VARCHAR | Coordinates or address |
| `entry_fee` | DECIMAL | Entry cost |

### `Itinerary`
| Column | Type | Description |
|--------|------|-------------|
| `itinerary_id` | INT (PK) | Unique itinerary entry |
| `trip_id` | INT (FK) | References Trips |
| `place_id` | INT (FK) | References Places |
| `visit_time` | DATETIME | Scheduled visit time |

---

## 📁 Project Structure

```
tripmate/
├── android/                    # Android native config
├── ios/                        # iOS native config
├── lib/
│   ├── main.dart               # App entry point
│   ├── core/
│   │   ├── constants/          # App-wide constants
│   │   ├── theme/              # App theme & colors
│   │   └── utils/              # Helper functions
│   ├── data/
│   │   ├── models/             # Data models (User, Trip, Place, Itinerary)
│   │   ├── repositories/       # Data access layer
│   │   └── services/           # API service calls (Dio)
│   ├── features/
│   │   ├── auth/               # Login & Register screens
│   │   ├── dashboard/          # Home / Dashboard screen
│   │   ├── trips/              # Create & manage trips
│   │   ├── places/             # Place list & selection
│   │   ├── itinerary/          # Generated itinerary view
│   │   └── profile/            # User profile screen
│   └── widgets/                # Shared reusable widgets
├── assets/
│   ├── images/
│   └── icons/
├── backend/                    # Spring Boot backend (separate module)
│   ├── src/main/java/
│   │   └── com/tripmate/
│   │       ├── controllers/
│   │       ├── services/
│   │       ├── repositories/
│   │       └── models/
│   └── src/main/resources/
│       └── application.properties
├── pubspec.yaml
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- [Flutter SDK](https://flutter.dev/docs/get-started/install) (>= 3.x)
- [Dart SDK](https://dart.dev/get-dart)
- [Android Studio](https://developer.android.com/studio) or VS Code
- [Java JDK 17+](https://adoptium.net/)
- [MySQL 8.x](https://dev.mysql.com/downloads/)

---

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/tripmate.git
cd tripmate
```

---

### 2. Backend Setup (Spring Boot)

```bash
cd backend
```

Configure your database in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/tripmate_db
spring.datasource.username=your_mysql_username
spring.datasource.password=your_mysql_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
server.port=8080
```

Create the MySQL database:

```sql
CREATE DATABASE tripmate_db;
```

Run the backend:

```bash
./mvnw spring-boot:run
```

The API will be available at `http://localhost:8080`

---

### 3. Flutter App Setup

```bash
cd ../  # back to root
flutter pub get
```

Update the base API URL in `lib/core/constants/api_constants.dart`:

```dart
const String baseUrl = 'http://10.0.2.2:8080/api'; // Android emulator
// const String baseUrl = 'http://YOUR_LOCAL_IP:8080/api'; // Physical device
```

Run the app:

```bash
flutter run
```

---

## 🔌 API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/register` | Register new user |
| `POST` | `/api/auth/login` | Login user |

### Trips
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/trips/{userId}` | Get all trips for a user |
| `POST` | `/api/trips` | Create new trip |
| `PUT` | `/api/trips/{tripId}` | Update trip |
| `DELETE` | `/api/trips/{tripId}` | Delete trip |

### Places
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/places` | Get all places |
| `GET` | `/api/places/{destination}` | Get places by destination |

### Itinerary
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/itinerary/{tripId}` | Get itinerary for a trip |
| `POST` | `/api/itinerary/generate` | Auto-generate optimized itinerary |

---

## 📱 Screens

| Screen | Description |
|--------|-------------|
| **Splash Screen** | App launch screen with branding |
| **Login / Register** | Secure authentication screens |
| **Dashboard** | Overview of upcoming and past trips |
| **Create Trip** | Set destination, dates, and budget |
| **Place List** | Browse and select places to visit |
| **Itinerary** | View the auto-generated optimized day plan |
| **Profile** | Manage account and preferences |

---

## 🗓️ Development Roadmap

```
✅ Phase 1 — Setup
   ├── Flutter project initialized
   ├── Spring Boot project configured
   └── MySQL database created

🔄 Phase 2 — Backend Development
   ├── REST API controllers
   ├── Service layer logic
   └── Database integration

🔄 Phase 3 — Flutter UI Development
   ├── All screens built
   └── API integration via Dio

⏳ Phase 4 — Smart Scheduling Logic
   └── Route optimization algorithm

⏳ Phase 5 — Testing & Polish
   ├── End-to-end testing
   ├── Bug fixes
   └── UI/UX improvements
```

---

## 🔮 Future Enhancements

- 🗺️ **Google Maps Integration** — Real-time navigation within the app
- 🤖 **AI-Based Recommendations** — Personalized place suggestions
- 🏨 **Hotel Booking** — In-app accommodation search and booking
- ☁️ **Weather Forecast** — Live weather data per destination
- 🌐 **iOS Support** — Extend to Apple devices
- 📤 **Export Itinerary** — Share as PDF or via messaging apps

---

## 🤝 Contributing

Contributions are welcome! Here's how to get started:

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add some amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

Please make sure your code follows the existing code style and includes appropriate comments.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

Built with ❤️ using Flutter & Spring Boot

⭐ Star this repo if you found it helpful!

</div>
