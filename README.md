

# RAKTDAAN 🩸
*Where You Bond By Blood - Connecting Blood Donors & Recipients Instantly*

![React](https://img.shields.io/badge/React-19-blue?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue?style=flat-square&logo=typescript)
![Vite](https://img.shields.io/badge/Vite-Frontend-purple?style=flat-square&logo=vite)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-Styling-blue?style=flat-square&logo=tailwindcss)

---

## 🌟 Project Overview

**RAKTDAAN** is a real-time blood donation management platform designed to connect blood donors, recipients, hospitals, and administrators through a centralized web application.

The platform focuses on simplifying blood donation workflows, emergency blood requests, donor discovery, availability management, verification, and administrative operations through a responsive and user-friendly interface.

---

## 🎯 Project Purpose

The main goal of RAKTDAAN is to make it easier for people and healthcare organizations to coordinate blood donation requirements, especially during urgent situations.

The platform provides functionality for:

- Donor registration and profile management
- Blood group and availability management
- Emergency blood requests
- Donor discovery and matching
- Hospital registration and management
- Donation history
- Document verification
- Administrative management
- Location-based donor discovery
- Real-time data updates
- Blood donation campaigns

---

## 🚀 Key Features

### 🧑‍💉 Donor Features

- Secure donor registration
- Donor profile management
- Blood group information
- Availability status
- Donation history
- Location-based donor discovery
- Emergency blood request alerts
- Document upload and verification
- Donor verification workflow

### 🏥 Hospital Features

- Hospital registration
- Blood requirement management
- Emergency SOS blood requests
- Donor discovery based on blood group and availability
- Request tracking
- Hospital verification workflow

### 🚨 Emergency SOS System

- Creation of urgent blood requests
- Location-based donor discovery
- Emergency request broadcasting
- Donor response tracking
- Real-time updates for active requests

### 🛡️ Admin Dashboard

- Donor management
- Hospital management
- User verification
- Document verification
- Team management
- Role-based access
- Department organization
- System statistics and monitoring

### 📍 Location Features

- Location-based donor discovery
- Geolocation support
- Distance-based donor filtering
- Location information for emergency requests

### 🎨 UI/UX

- Responsive design
- Mobile-friendly navigation
- Modern medical-themed interface
- Loading states
- Toast notifications
- Popup alerts
- Smooth navigation
- Reusable React components

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| Backend | Convex |
| Database | Convex Database |
| Authentication | Convex Auth / Firebase Integration |
| File Storage | Firebase Storage / Convex File Storage |
| UI Libraries | Lucide React, Framer Motion, Sonner |
| APIs & Services | Geolocation API, Push Notifications |
| Deployment | Netlify |

---

## 🏗️ Application Architecture

The application follows a modern frontend-backend architecture.

```text
User
  ↓
React Frontend
  ↓
Reusable Components / Hooks
  ↓
Convex Backend
  ↓
Database & Server Functions
  ↓
Real-time Data Updates
```
---
Additional services such as Firebase are used for authentication and storage-related functionality.

The frontend communicates with the backend to perform operations such as donor management, hospital management, blood requests, verification, and other application workflows.

---

## 📁 Project Structure
```text
RAKTDAAN/
├── public/
│   └── Static assets and images
│
├── src/
│   ├── components/
│   │   ├── AdminDashboard.tsx
│   │   ├── DonorRegistration.tsx
│   │   ├── HospitalRegistration.tsx
│   │   ├── SosAlert.tsx
│   │   ├── LiveDonorAlert.tsx
│   │   ├── NotificationPopup.tsx
│   │   └── ScrollToTopButton.tsx
│   │
│   ├── firebase/
│   │   └── Firebase configuration and authentication
│   │
│   ├── hooks/
│   │   └── Custom React hooks
│   │
│   ├── lib/
│   │   └── Utility functions
│   │
│   └── types/
│       └── TypeScript type definitions
│
├── convex/
│   ├── schema.ts
│   ├── admin.ts
│   ├── donors.ts
│   ├── hospitals.ts
│   ├── campaigns.ts
│   ├── teams.ts
│   └── fileStorage.ts
│
├── .env.example
├── netlify.toml
├── vite.config.ts
└── package.json
```
## 🔧 Important Backend Modules

The Convex backend contains modules responsible for different application operations.

---

### User & Authentication

Handles user-related information and authentication workflows.

---

## Donor Management

Responsible for donor information, availability, donation-related data, and donor operations.

---

## Hospital Management

Handles hospital registration, verification, blood requirements, and hospital-related operations.

---

## SOS Requests

Manages emergency blood requests and the associated donor response workflow.

---

## Team Management

Provides administrative team management and role-based access functionality.

---

## File Storage

Handles document and image upload functionality used by the application.

---

## 📊 Data Management

The application uses Convex for backend operations and database management.

The database contains information related to different application entities such as:

Users
Donors
Hospitals
Blood requests
Donation records
Verification information
Teams
Campaigns
Uploaded files

The backend functions are organized according to these different responsibilities to keep the application modular and maintainable.

---

## 🔐 Security
The application includes several security-oriented features:
Authentication
Role-based access control
Protected administrative functionality
User verification
Document verification
Form validation
Controlled file uploads
Environment variables for sensitive configuration

Sensitive configuration values should be stored in environment variables rather than directly inside the source code.

---

## 🚀 Getting Started
Prerequisites

Make sure you have the following installed:

Node.js 18 or higher
npm
Git
Convex CLI
Firebase CLI (if required for the configured services)
Clone the Repository

git clone https://github.com/anuragacharya15/RAKTDAAN.git
cd RAKTDAAN
Install Dependencies
npm install
Environment Variables

Create a .env file in the project root using .env.example as a reference.

Add the required configuration values for the project services.

Do not commit the .env file to GitHub.

Start the Development Server
npm run dev

The application will be available at:

http://localhost:5173

---

## 📜 Available Scripts
npm run dev
npm run build
npm run lint

Additional scripts configured in the project can be used for frontend/backend development and deployment workflows.

---

## 🌐 Deployment

The frontend is configured for deployment using Netlify.

The project includes:

netlify.toml

for deployment configuration.

For local development, environment variables and the required backend services must be configured before running the application.

---

## 🔮 Future Improvements
Potential improvements for the platform include:
Advanced donor recommendation
AI-assisted blood donor matching
Improved emergency notification system
Advanced analytics dashboard
Mobile application
More detailed hospital inventory management
Enhanced notification preferences
Improved accessibility
Automated testing and monitoring

---

## 📌 Project Highlights
Real-time blood donation workflows
Donor and hospital management
Emergency SOS requests
Location-based donor discovery
Administrative dashboard
Document verification
Responsive React interface
Convex-powered backend
Firebase integration
Modular and reusable component architecture

---

## 👨‍💻 Author
Anurag Acharya
GitHub: https://github.com/anuragacharya15
LinkedIn: https://www.linkedin.com/in/anurag-acharya-b93485286/

---

## 📄 License
This project is available for educational and portfolio purposes.