# PortLink
### Smart Port Cargo & Shipping Management System

PortLink is a web-based port management system designed to bring key port operations into one place. It supports the management of shipping companies, ships, ship visits, cargo shipments, containers, warehouse storage, and port charges.

The goal is to make port activities easier to coordinate, improve cargo visibility, and give each type of user access to the information and tools relevant to their role.

---

## Table of Contents

- [Project Overview](#project-overview)
- [UI Preview](#ui-preview)
- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [User Roles](#user-roles)
- [System Workflow](#system-workflow)
- [Technology Stack](#technology-stack)
- [API Overview](#api-overview)
- [Getting Started](#getting-started)
- [Project Team](#project-team)
- [Project Status](#project-status)

## Project Overview

PortLink brings several port-management activities together through a central system:

- Ship and shipping-company records
- Ship arrivals, departures, and berth assignments
- Import and export shipments
- Cargo and container records
- Warehouse storage and cargo status
- Port charges, payments, and billing records

The system is intended for three main user groups: **Admin**, **Shipping Company**, and **Port Operator**.

## UI Preview

The following screenshots show the current PortLink interface designs.

### Login

![PortLink login screen](assets/login.jpg)

### Admin Dashboard

![PortLink admin dashboard](assets/admin-dashboard.jpg)

### Shipment Tracking

![PortLink shipment tracking screen](assets/shipment-tracking.jpg)

## Problem Statement

Port operations involve many connected records and stakeholders. When information is scattered across separate processes, it can be difficult to coordinate ship visits, locate cargo, manage storage, and keep track of charges.

PortLink addresses these challenges with:

| Challenge | PortLink approach |
|---|---|
| Company, ship, and visit records are scattered | Keep port information in a central PostgreSQL database |
| Cargo location and status are difficult to follow | Provide cargo and shipment status tracking |
| Ship visits and berth assignments are difficult to coordinate | Maintain arrival, departure, and berth records |
| Container and warehouse information is difficult to manage | Maintain container details and storage records |
| Charges and payments are tracked separately | Link port charges, payments, and billing records |
| Different users need different information | Provide role-specific dashboards |

## Key Features

### 1. Companies & Ships
Register and manage shipping companies and their ships.

### 2. Arrival & Departure
Record ship visits, including arrival and departure information.

### 3. Cargo & Shipments
Manage shipments associated with ships, including import and export operations.

### 4. Container Management
Maintain container details and the cargo associated with each container.

### 5. Warehousing
Record warehouse storage and track the current status of stored cargo.

### 6. Payments & Billing
Manage port charges, payment information, and billing records.

### 7. Cargo Tracking
Monitor shipment and cargo status throughout port operations.

### 8. Role-Based Dashboards
Provide separate workspaces for administrators, shipping companies, and port operators.

## User Roles

| Role | Main responsibilities |
|---|---|
| **Admin** | Manage ships, companies, ports, berths, and employees; view reports |
| **Shipping Company** | Register ships, create shipments, add cargo, manage containers, and track shipments |
| **Port Operator** | Record ship arrivals, assign berths, handle cargo and warehouse operations, and update cargo status |

## System Workflow

A typical ship and cargo lifecycle in PortLink follows these steps:

1. **Registration** – A shipping company registers a ship.
2. **Arrival** – The ship arrives at the port and its visit is recorded.
3. **Berthing** – A berth is assigned to the ship.
4. **Shipments** – Cargo shipments are created and processed.
5. **Handling** – Cargo and containers are managed.
6. **Storage** – Cargo is placed in a warehouse when required.
7. **Delivery** – Cargo proceeds to delivery.
8. **Billing** – Relevant port charges and payments are recorded.

## Technology Stack

The project presentation identifies the following implementation technologies:

| Layer | Technology |
|---|---|
| Backend | Laravel 11, PHP 8.3, REST API |
| Frontend | React 18, Vite, Tailwind CSS |
| Rendering | Client-Side Rendering (CSR) |
| Database | PostgreSQL 15+ |
| Cache | Redis |
| Real-time chat | Node.js, Socket.IO |
| Payment integration | SSLCommerz, bKash, Nagad |
| Development / deployment tools | GitHub Actions, S3 or Cloudinary |

> **Note:** This table reflects the technology stack specified in the project presentation. Update it if the implemented stack differs.

## API Overview

The project presentation outlines the following REST API resource groups:

| Endpoint | Purpose |
|---|---|
| `/api/auth` | Login and registration |
| `/api/companies` | Shipping-company management |
| `/api/ships` | Ship management |
| `/api/ports` | Port management |
| `/api/cargo` | Cargo management |
| `/api/shipments` | Shipment management |
| `/api/containers` | Container management |
| `/api/warehouses` | Warehouse management |
| `/api/payments` | Payment management |

## Getting Started

The project presentation specifies Laravel 11, PHP 8.3, React 18 with Vite, PostgreSQL 15+, and Redis. It does not specify the repository's folder layout, exact environment variables, or setup scripts, so the commands below are a general starting point. Adjust the paths and configuration to match the actual repository.

### Prerequisites

- PHP 8.3
- Composer
- Node.js and npm
- PostgreSQL 15+
- Redis

### Backend setup

```bash
# Clone the repository
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_DIRECTORY>

# Install PHP dependencies
composer install

# Create the environment file
cp .env.example .env

# Generate the Laravel application key
php artisan key:generate
```

Configure the database and Redis connection values in the backend `.env` file, then run:

```bash
php artisan migrate
php artisan serve
```

### Frontend setup

Open the frontend directory (the directory containing its `package.json`) and run:

```bash
npm install
npm run dev
```

Use the actual frontend directory and available npm scripts from your repository.

## Project Team

| Name | Responsibility |
|---|---|
| Maria | Backend |
| Shahriar Hasan Sarzin | Team Leader |
| Mahir Shahriar Zaman | Frontend |

## Project Status

The project presentation outlines three milestones:

- **Milestone 1 (Weeks 1–4):** Requirement analysis, system design, UI/UX wireframes, and project setup.
- **Milestone 2 (Weeks 5–7):** Database creation, frontend and backend development, authentication, and core modules.
- **Milestone 3 (Weeks 8–10):** Integration, testing, bug fixing, deployment, and final presentation.

## Contributing

Coordinate contributions with the project team and follow the repository's existing coding conventions and branch workflow.

## License

No license information was included in the project presentation. Add a `LICENSE` file and update this section if the project is intended to be distributed or reused.
