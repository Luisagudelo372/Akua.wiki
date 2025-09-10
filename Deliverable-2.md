# Deployment Diagram
![Image](https://github.com/user-attachments/assets/48005fe8-ade7-4b45-92c6-e0d73d5dd9f7)

---

# Component Diagram

![Component Diagram](https://github.com/DorianAlejandroGuisaoO/Taller1_P1/blob/b81e8bc59ad0db36dd0d9d74382cefb2948f1d2b/Component%20Diagram.jpg)

## Component Diagram Summary

### **Architectural Overview**

Akua is a web platform that provides personalized and optimized tourist experiences. Its architecture follows a layered design, ensuring separation of concerns and clear integration points:

Presentation Layer: Web UI and REST API handle user interaction and API requests.

Application Services: Core business logic modules (Akua is a web platform that provides personalized and optimized tourist experiences. Its architecture follows a layered design, ensuring separation of concerns and clear integration points:

Presentation Layer: Web UI and REST API handle user interaction and API requests.

Application Services: Core business logic modules (Authentication, Profile, Route Planner, Search, Reviews, Cost Estimator).

Persistence Layer: Central PostgreSQL database storing users, routes, places, and reviews.

Integration Adapters: Components that encapsulate external service communication (AI Orchestrator, Maps Adapter).

External APIs: Third-party services providing AI recommendations and geolocation/routing.Authentication, Profile, Route Planner, Search, Reviews, Cost Estimator).

Persistence Layer: Central PostgreSQL database storing users, routes, places, and reviews.

Integration Adapters: Components that encapsulate external service communication (AI Orchestrator, Maps Adapter).

External APIs: Third-party services providing AI recommendations and geolocation/routing.

This structure highlights integration aspects and ensures consistency with the data model (Users, Routes, Places, Reviews).

### **Modules and Responsibilities**

Presentation Layer

Web UI (<<UI>>)
Provides the user-facing interface (browser-based). Collects input (location, dates, budget, preferences) and displays routes, maps, reviews, and cost estimates.
Depends on: REST Services.

REST API (<<framework>>)
Django-based API gateway. Validates requests, manages sessions, and delegates calls to services.
Provides: REST Services to Web UI.
Depends on: Application Services.

Application Services

Authentication
Manages user login, logout, registration, and session handling.
Depends on: Persistence.

Profile & Preferences
Stores and manages user profiles, visited places, and travel preferences.
Depends on: Persistence.

Route Planner
Generates and manages tourist routes. Balances time, distance, budget, and preferences.
Depends on: Persistence, AI Suggestion, Maps Data.

Search Service
Retrieves and filters places (events, restaurants, hotels) by location, type, price, and ratings.
Depends on: Persistence, Maps Data.

Reviews Service
Manages user reviews and ratings for places. Allows CRUD operations and aggregates scores.
Depends on: Persistence.

Cost Estimator
Provides cost calculations for routes and activities based on stored data and AI predictions.
Depends on: Persistence, AI Suggestion.

Persistence Layer

PostgreSQL DB (<<database>>)
Stores and secures all entities: Users, Routes, Routes_Places (links), Places, Reviews.
Provides: Persistence interface to services.
Constraints: unique usernames, hashed passwords, max 10 routes per user, daily backups.

Integration Adapters

AI Orchestrator (<<adapter>>)
Encapsulates communication with the AI Recommendation API. Formats requests, enforces limits, and normalizes outputs.
Provides: AI Suggestion.
Depends on: AI API.

Maps Adapter (<<adapter>>)
Encapsulates Google Maps services (geocoding, distances, routes, nearby places). Handles quotas, retries, and caching.
Provides: Maps Data.
Depends on: Google Maps API.

External APIs

AI API (<<external>>)
Provides intelligent recommendations and cost estimation hints.
Provides: AI Recommendation to AI Orchestrator.

Google Maps API (<<external>>)
Provides accurate maps, distances, and geolocation data.
Provides: Maps Services to Maps Adapter.

### **Alignment with ERD**

Users → Authentication, Profile & Preferences.

Routes & Routes_Places → Route Planner.

Places → Search Service & Cost Estimator.

Reviews → Reviews Service.

Database → Central PostgreSQL component storing all entities.

### **Consistency with Requirements**

Functional Requirements (FN01–FN20) covered by services.

Database Requirements (DB01–DB05) enforced by DB and Persistence.

Usability (US01–US05) supported via Web UI + REST API integration with Maps.

---

# Data Model

![Data Model](https://github.com/DorianAlejandroGuisaoO/Taller1_P1/blob/4c65852e362b3f88fd891d02d98b61a769e1236b/Diagrama%20Datos%20Akua%20Final1111.drawio.png)

Our system is built on a data model that organizes trips, routes, places, users, and reviews to create a smooth travel experience. Each user has a profile with personal information, login credentials, and the ability to store visited places or multimedia. Users can explore different routes, which include details such as origin, destination, distance, and estimated time. Routes are connected to places, which provide information about events, restaurants, hotels, and estimated costs. Additionally, users can leave reviews, including a qualification and description, to share their experiences with others. By linking users, routes, places, and reviews, the system ensures that travelers can easily plan their journeys, discover new destinations, and rely on shared feedback for better decision-making.

---

# Mockups
![Home Page](https://github.com/DorianAlejandroGuisaoO/Taller1_P1/blob/b450ab202e7cddbef0cc835ac706524c627283fd/Home%20Page%20-%20Desktop.png)
---

# Repository

https://github.com/Luisagudelo372/Akua

---

# Video

---

# Project Management

- Backlog: https://github.com/Luisagudelo372/Akua/projects?query=is%3Aopen
- Weeklies:  https://github.com/Luisagudelo372/Akua/wiki/Weeklies-&-Retrospectives#sprint-2
