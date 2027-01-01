# Mancinginn — Fishing Community & Spot Booking App

Mancinginn is a collaborative academic project focused on the fishing community. It is designed to connect anglers with fishing spots, support fishing-spot operators, and provide features for booking, events, and community interaction.

## Project Overview

The codebase contains a mobile application and a backend API.

### Main Capabilities

- **Fishing spot discovery:** browse, search, view details, and find nearby fishing spots.
- **Spot management:** fishing-spot owners can submit and manage spots, including location, operating hours, pricing, seats, and facilities.
- **Seat booking:** view available seats, create bookings, check booking history, and prevent overlapping bookings.
- **Fishing events and tournaments:** browse events, register, manage event tickets, and support event approval workflows.
- **Community features:** publish fishing activity feeds, report posts, write reviews, and view a leaderboard.
- **Notifications:** retrieve notifications and mark them as read.
- **Owner dashboard:** manage fishing spots, view statistics, and access wallet and transaction features.
- **Administration:** review spot submissions, manage wild spots, moderate community content, and approve events or owner upgrades.

Feature availability may depend on backend configuration and database data.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Mobile application | React Native, Expo, TypeScript |
| Navigation | Expo Router, React Navigation |
| Backend | Node.js, Fastify |
| Database | MySQL (`mysql2`) |
| Authentication | JWT, bcryptjs |
| File uploads | Fastify Multipart, fastify-multer |
| API communication | Axios |

## Repository Structure

```text
.
├── app/                  # Mobile application screens and routes
├── assets/               # Application assets
├── components/            # Reusable UI components
├── constants/             # Shared configuration and theme
├── hooks/                 # Custom React hooks
├── service/               # API and notification services
├── types/                 # TypeScript types
├── utils/                 # Utility functions
└── backend/
    ├── server.js          # Backend entry point
    └── src/
        ├── config/        # Database configuration
        ├── controllers/   # Application logic
        ├── middleware/    # Authentication and upload middleware
        └── routes/        # API routes
```

## Getting Started

### Prerequisites

- Node.js and npm
- MySQL server
- Expo-compatible development environment (Expo Go or an emulator)

### 1. Set up the mobile application

From the project root:

```bash
npm install
npx expo start
```

### 2. Set up the backend

Open a separate terminal:

```bash
cd backend
npm install
npm run dev
```

Configure the required environment variables for the backend database connection, authentication, and other services before running it. Do not commit credentials or private environment files to Git.

## Credits & Project Context

Mancinginn is a collaborative university project developed as part of a team assignment. This repository showcases the latest version of the project, originally maintained in [muhiban12/AppMancing](https://github.com/muhiban12/AppMancing).

The project is featured in this repository as part of my academic portfolio, with recognition of the collaborative work and contributions of all team members.
---

**Mancinginn** — a digital space for anglers and fishing-spot communities.
