# Deployment Diagram
![Image](https://github.com/user-attachments/assets/f196171a-6d8b-4e31-a852-392f185b5a83)
---
## Overview
This deployment diagram illustrates the architecture of the Akua Django web application, showing the distribution of components across different devices and execution environments.

## Client Devices
The system supports multiple client devices that access the application through web browsers:

### PC Client Device
- **Execution Environment**: Windows, MacOS
- **Component**: Web Browser
- **Connection**: HTTP communication with the GCP server

### Mobile Client Device
- **Execution Environment**: Android, iOS
- **Component**: Web Browser
- **Connection**: HTTP communication with the GCP server

## Server Infrastructure

### GCP Server (Main Application Server)
The core application runs on a Google Cloud Platform server with the following configuration:

#### Execution Environment
- **Operating System**: Windows
- **Runtime Components**:
  - **Language**: Python
  - **Package Manager**: pip
  - **Version Control System**: git

#### Project Structure
The **Akua Django Project** contains:

##### Dependencies Management
- **requirements.txt**: Configuration file that specifies project dependencies and links to the installed components

##### Application Layer
- **Framework**: Django (web framework)
- **Libraries**: Pillow (image processing library)

##### Application Modules
The system is organized into three main Django applications:
- **trip**: Handles travel-related functionality
- **users**: Manages user authentication and profiles  
- **reviews**: Processes user reviews and ratings

##### Data Layer
- **Database**: PostgreSQL
- **Tables**:
  - **routes**: Stores travel route information
  - **user**: Contains user account data
  - **review**: Manages review and rating data

## External Services

### Bootstrap Server
- **Purpose**: Provides CSS framework and UI components
- **Connection**: HTTP communication with the GCP server

### Gemini Server
- **Purpose**: AI service integration (likely for enhanced features)
- **Connection**: HTTP communication with the GCP server

---

# Component Diagram

<img width="782" height="681" alt="IMG_2408" src="https://github.com/user-attachments/assets/2f016323-2409-49e2-b7d3-eb5f74947f6f" />
## Component Diagram Summary

## 1. Architectural Overview
The Akua platform is organized into **modular Django apps**, each encapsulating specific responsibilities and functional requirements (FN/US). These apps interact with a central **PostgreSQL database** for persistence and integrate with external services (AI API and Google Maps API) via adapters.  

This design provides **clear separation of concerns**:  
- **Users App** → manages authentication and user profiles.  
- **Trip App** → manages routes, places, and cost estimation.  
- **Reviews App** → manages reviews and ratings.  
- **Core App** → provides shared utilities and usability features.  
- **Adapters** → connect the system to external APIs.  

---

## 2. Modules and Responsibilities

### **Users App**
- **Responsibilities**:  
  - Handle user registration, login, authentication (FN01–FN03).  
  - Manage user profiles, preferences, and visited places (FN14–FN20).  
- **Interactions**: Requires persistence from PostgreSQL DB.  

---

### **Trip App**
- **Responsibilities**:  
  - Manage routes and associated places (FN04–FN05).  
  - Provide AI-driven route generation, cost estimation, and visited places tracking (FN08–FN13).  
- **Interactions**:  
  - Requires persistence from DB.  
  - Uses **AI Orchestrator → AI API** for recommendations and cost estimation.  
  - Uses **Maps Adapter → Google Maps API** for distances, routing, and geolocation.  

---

### **Reviews App**
- **Responsibilities**:  
  - Manage user reviews and ratings (FN06, FN11, FN16).  
  - Allow modification and real-time updates of ratings (FN18–FN19).  
- **Interactions**: Requires persistence from DB.  

---

### **Core App**
- **Responsibilities**:  
  - Provides shared utilities, error handling, and consistency checks.  
  - Supports usability requirements: interactive maps, error messages, responsive design, and visual consistency (US01–US05).  
- **Interactions**: Requires persistence from DB.  

---

### **PostgreSQL Database (<<database>>)**  
- **Responsibilities**:  
  - Centralized data persistence for all apps.  
  - Enforces constraints: unique usernames, secure password hashing, route limits, daily backups.  
- **Provides**: Persistence services to all apps.  

---

### **Integration Adapters**
- **AI Orchestrator (<<adapter>>)**  
  - Encapsulates communication with AI API.  
  - Provides normalized AI suggestions and cost predictions.  
- **Maps Adapter (<<adapter>>)**  
  - Encapsulates Google Maps API interactions.  
  - Provides map data, routes, and distance calculations.  

---

### **External APIs**
- **AI API (<<external>>)** → Personalized suggestions and cost estimation.  
- **Google Maps API (<<external>>)** → Geolocation, routes, distances, places.  

---

## 3. Alignment with ERD
- **Users →** Users App.  
- **Routes & Routes_Places →** Trip App.  
- **Places →** Trip App.  
- **Reviews →** Reviews App.  
- **Database →** PostgreSQL DB.  

---

## 4. Consistency with Requirements
- **Functional Requirements (FN01–FN20)** are distributed among the apps.  
- **Database Requirements (DB01–DB05)** are handled by PostgreSQL DB.  
- **Usability Requirements (US01–US05)** are addressed by Core App and Web UI.  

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

Link: https://youtu.be/UUEKS0axhwY 

---

# Project Management

- Backlog: https://github.com/Luisagudelo372/Akua/projects?query=is%3Aopen
- Weeklies:  https://github.com/Luisagudelo372/Akua/wiki/Weeklies-&-Retrospectives#sprint-2
