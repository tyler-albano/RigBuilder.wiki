# RigBuilder
Android app for comparing PC part prices and building custom rigs.

## Project Description
RigBuilder is an Android mobile application designed to help users compare computer components and plan custom PC builds in one centralized platform.

### Changes Made
- Initial concept focused on full feature implementation (price comparison, compatibility, Firebase integration)
- Updated to an **incremental development approach**
- Current version is a **working prototype** demonstrating core UI and data structure using RecyclerView

---

## Problem Being Addressed
Building a PC requires comparing prices across multiple websites and ensuring compatibility between parts. This process is time-consuming and confusing.

### Changes Made
- No change to the core problem
- Refined focus to first solve **data visibility and organization** before full comparison and compatibility features

---

## Platform
- Android (Primary platform)
- Developed using Android Studio
- Programming Language: Kotlin / Java

### Changes Made
- Standardized development to **Kotlin only**
- Confirmed Android Studio as the primary development environment

---

## Front-End and Back-End Support

### Front-End
- Android UI built with XML and Kotlin
- RecyclerView implemented for dynamic list display
- Basic UI layout with title and scrollable content

### Back-End
- Currently using **local mock data**
- Data structured using Kotlin data classes (`PCPart`)
- Data stored in a mock provider (`MockPartsData`)

### Changes Made
- Firebase removed from current implementation (moved to future phase)
- Replaced planned backend with **mock data for development and testing**
- Introduced **RecyclerView architecture** for scalable UI

---

## Functionality

### Current Functionality
- Display a list of PC parts
- Show part details (name, category, brand, price)
- Scrollable UI using RecyclerView

### Planned Functionality
- Search and filter PC parts
- Compare prices across retailers
- Build planner for custom PCs
- Compatibility checker
- Budget tracking

### Changes Made
- Reduced scope to focus on **core UI functionality first**
- Separated features into **current vs planned**
- Prioritized building a working prototype before adding advanced features

---

## Design (Wireframes)
Wireframes illustrate:
- Home screen
- Product listing screen
- Product detail screen
- Build planner screen
- User profile screen

![Wireframes](docs/wireframes.png)

### Changes Made
- Wireframes remain consistent with original design
- Current implementation reflects **Product Listing screen only**
- Other screens deferred to later development stages

---

## Technologies Used

### Current Technologies
- Android Studio
- Kotlin
- XML layouts
- RecyclerView
- Android SDK

### Planned Technologies
- Firebase (Authentication, Firestore)
- REST APIs / JSON

### Changes Made
- Firebase and APIs moved to **future implementation**
- Added RecyclerView as a key technology used in current build