# Angular E-Commerce Pro ![Angular](https://img.shields.io/badge/Angular-15+-DD0031?style=flat-square&logo=angular&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-4.9-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

A professional **E-Commerce Management System** built with Angular 15+, showcasing enterprise-grade architecture patterns including lazy-loaded modules, reactive forms, service-layer abstraction, and a responsive dashboard UI.

## 📸 Screenshots

| ProductList | ProductDetail 
|-----------|------------- 
| ![ProductList](./assets/img/angular-ecom/ProductList.png) | ![ProductDetail](./assets/img/angular-ecom/ProductDetail.png)

| OrderList | OrderDetail 
|-----------|------------- 
| ![OrderList](./assets/img/angular-ecom/Orderlist.png) | ![OrderDetail](./assets/img/angular-ecom/OrderDetail.png)

| SalesReport | InventoryReport 
|-----------|------------- 
| ![SalesReport](./src/app/shared/images/Order/SalesReport.png) | ![InventoryReport](./src/app/shared/images/Order/InventoryReport.png)


---

## Features

- **Product Management** — Full CRUD operations with reactive form validation
- **Order Tracking** — View and manage customer orders with status updates
- **Sales & Inventory Reports** — Summary dashboards with computed metrics
- **Lazy-Loaded Modules** — Optimized bundle splitting per feature module
- **Reactive Forms** — Complex form handling with custom validators
- **Search & Filter** — Real-time filtering on product and order lists
- **Responsive Layout** — Sidebar navigation with collapsible mobile menu
- **HTTP Interceptor** — Centralized auth token injection pattern
- **Clean Architecture** — Core/Shared/Feature module separation

---

## Module Breakdown

| Module | Components | Description |
|--------|-----------|-------------|
| **Products** | List, Form, Detail | Full CRUD with search, pagination-ready |
| **Orders** | List, Detail | Order tracking with status badges |
| **Reports** | Sales, Inventory | Aggregated metrics and summary tables |
| **Shared** | Navbar, Sidebar, ConfirmDialog | Reusable UI components |
| **Core** | Services, Models, Interceptors | Singleton services and data models |

---

## Tech Stack

| Technology | Purpose |
|-----------|---------|
| Angular 15+ | Frontend framework |
| TypeScript 4.9 | Type-safe development |
| RxJS 7.8 | Reactive data streams |
| Angular Router | SPA navigation with lazy loading |
| Reactive Forms | Form handling and validation |
| Bootstrap 5.3 | Responsive UI framework |
| Bootstrap Icons | Icon library |

---

## Getting Started

### Prerequisites

- Node.js 16+ and npm 8+
- Angular CLI (`npm install -g @angular/cli`)

### Installation

```bash
# Clone the repository
git clone https://github.com/vivekparekh/Angular-ECommerce-Pro.git

# Navigate to project directory
cd Angular-ECommerce-Pro

# Install dependencies
npm install

# Start development server
ng serve
```

Navigate to `http://localhost:4200/`. The app will automatically reload on source changes.

### Build

```bash
# Production build
ng build --configuration production

# Development build
ng build
```

---

## Project Structure

```
src/app/
├── app.module.ts                  # Root module
├── app.component.ts               # Root component with layout
├── app-routing.module.ts          # Top-level routes with lazy loading
├── core/
│   ├── models/                    # TypeScript interfaces
│   ├── services/                  # Singleton data services
│   └── interceptors/              # HTTP interceptors
├── modules/
│   ├── products/                  # Product CRUD feature module
│   ├── orders/                    # Order management feature module
│   └── reports/                   # Reporting feature module
└── shared/
    ├── shared.module.ts           # Shared declarations and exports
    ├── components/                # Reusable UI components
    └── pipes/                     # Custom pipes
```

---

## Architecture Highlights

- **Module-based architecture** with clear separation of concerns
- **Core module** loaded once at app root for singleton services
- **Shared module** imported by feature modules for common UI
- **Feature modules** lazy-loaded for optimized initial bundle size
- **Service abstraction** with Observable-based data layer (ready for REST API integration)
- **Interceptor pattern** for cross-cutting concerns (auth, logging)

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