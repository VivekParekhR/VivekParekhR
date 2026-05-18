# 🏥 Hospital Management System

![React](https://img.shields.io/badge/React-18.2-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.3-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-6-CA4245?style=for-the-badge&logo=react-router&logoColor=white)

A comprehensive Hospital Management System built with React and TypeScript, featuring full CRUD operations for patient and appointment management, interactive dashboards, and reporting capabilities.

## ✨ Features

- **Patient Management** — Full CRUD with search, filter, and detailed patient profiles
- **Appointment Scheduling** — Create, update, and track appointments with calendar view
- **Interactive Dashboard** — Real-time statistics with visual stat cards
- **Reports & Analytics** — Patient demographics and appointment trend analysis
- **Responsive Design** — Modern UI with collapsible sidebar, works on all screen sizes
- **Form Validation** — Client-side validation for all data entry forms
- **Search & Filter** — Instant search across patients and appointments
- **Reusable Components** — DataTable, Modal, SearchBar, StatusBadge

## 📋 Module Overview

| Module | Features |
|--------|----------|
| **Dashboard** | Stat cards, quick overview, today's appointments |
| **Patients** | List, Add, Edit, Delete, View Details, Search |
| **Appointments** | List, Add, Edit, Delete, Calendar View, Status Tracking |
| **Reports** | Patient statistics, Appointment analytics, Department breakdown |

## 📸 Screenshots

| Dashboard | Patient List | Appointment Calendar |
|-----------|-------------|---------------------|
| ![Dashboard](./assets/img/react-hms/dashboard.png) | ![Patients](./assets/img/react-hms/patients.png) | ![Calendar](./assets/img/react-hms/calendar.png) |

## 🛠️ Tech Stack

- **Frontend:** React 18 with TypeScript
- **Build Tool:** Vite 5
- **Routing:** React Router v6
- **Styling:** Plain CSS with CSS Variables (custom design system)
- **State Management:** React Hooks (useState, useEffect, custom hooks)
- **Data Layer:** Mock service layer with simulated async operations

## 🚀 Getting Started

### Prerequisites

- Node.js 16+ installed
- npm or yarn package manager

### Installation

```bash
# Clone the repository
git clone https://github.com/vivek-parekh/React-HospitalMS.git

# Navigate to project directory
cd React-HospitalMS

# Install dependencies
npm install

# Start development server
npm run dev
```

The app will open at `http://localhost:3000`

### Build for Production

```bash
npm run build
npm run preview
```

## 📁 Folder Structure

```
React-HospitalMS/
├── src/
│   ├── types/          # TypeScript interfaces
│   ├── data/           # Mock data with realistic entries
│   ├── services/       # Service layer (CRUD operations)
│   ├── hooks/          # Custom React hooks
│   ├── components/
│   │   ├── Layout/     # Sidebar, Navbar, Layout wrapper
│   │   ├── common/     # Reusable UI components
│   │   └── Dashboard/  # Dashboard widgets
│   ├── pages/
│   │   ├── Patients/   # Patient CRUD pages
│   │   ├── Appointments/ # Appointment CRUD pages
│   │   └── Reports/    # Analytics & reports
│   └── router/         # Route configuration
├── index.html
├── vite.config.ts
├── tsconfig.json
└── package.json
```

## 🏗️ Architecture

- **Service Layer Pattern** — All data operations go through service files, making it easy to swap mock data with a real API
- **Custom Hooks** — Business logic encapsulated in reusable hooks (`usePatients`, `useAppointments`)
- **Component Composition** — Small, focused components composed together for complex UIs
- **Type Safety** — Full TypeScript coverage with strict mode enabled

---

## 👤 Author

**Vivek Parekh - Senior Specialist Software Engineer**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vivek-parekh-3b11a08a/)

---

## 📄 License

**Proprietary & Confidential**

Copyright (c) 2026 Vivek. All rights reserved.

This project and its source code are the exclusive intellectual property of Vivek. Authorized personal viewing on GitHub is permitted strictly for evaluation, peer-review, and educational purposes. 

Unauthorized copying, cloning, downloading, modifying, or distributing of this software via any medium is strictly prohibited. For full legal terms, please refer to the [LICENSE](./LICENSE) file in the root directory.


<p align="center"><i><b>"Building scalable solutions today, architecting intelligent systems for tomorrow."</b></i></p>