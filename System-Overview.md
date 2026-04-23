# System Overview

## What is Wasel Palestine?

Wasel Palestine is a backend API platform designed to support Palestinians in navigating daily movement challenges. The platform aggregates data related to road conditions, checkpoints, traffic incidents, and environmental factors, and exposes this information through a well-defined REST API.

---

## Problem Statement

Palestinians face daily mobility challenges due to checkpoints, road closures, and unpredictable conditions. There is no centralized, reliable system that aggregates real-time mobility intelligence and makes it accessible through a structured API.

---

## Solution

Wasel Palestine provides:
- A centralized registry of checkpoints and their real-time status
- Crowdsourced incident reporting with community verification
- Route estimation between any two locations
- Weather data integration for environmental context
- Alert system for real-time notifications

---

## Who Uses It?

| Role | Permissions |
|------|-------------|
| **Admin** | Full system control |
| **Moderator** | Verify incidents and reports |
| **Citizen** | Submit reports, subscribe to alerts |

---

## System Architecture

![System Architecture](![System Architecture](https://github.com/user-attachments/assets/db085641-38db-458c-a7b9-b303d0d3e8d3))

---

## Core Features

**1. Checkpoint & Incident Management**
Centralized registry of checkpoints with real-time status tracking and full incident lifecycle management.

**2. Crowdsourced Reporting**
Citizens submit reports with location, category, and description. Community voting determines credibility.

**3. Route Estimation**
Estimates routes between two locations using OpenStreetMap, with checkpoint delay analysis.

**4. Alerts & Notifications**
Users subscribe to alerts by area and incident type. Verified incidents trigger automatic notifications.

**5. Weather Integration**
Real-time weather data from OpenWeatherMap linked to checkpoints and incidents.

---

## Why Node.js + Express?

- **Scalability:** Non-blocking I/O handles high concurrent traffic efficiently
- **Security:** JWT authentication with access + refresh tokens
- **Maintainability:** Clean MVC architecture
- **Development Efficiency:** Large npm ecosystem, fast iteration