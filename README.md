# Mancinginn — Fishing Community & Spot Booking App

Mancinginn is a collaborative academic project focused on the fishing community. It is designed to connect anglers with fishing spots, support fishing-spot operators, and provide features for booking, events, and community interaction.

> **Project provenance:** This repository documents a copy of the latest project iteration found in [muhiban12/AppMancing](https://github.com/muhiban12/AppMancing). The original repository's latest commit is dated **January 7, 2026**, later than the latest commits found in `pancingin-web` and `PancinginWeb2` (November 25, 2025). This is a collaborative project; contributions should be attributed to the respective team members.

## Project Overview

The codebase contains a mobile application and a backend API.

### Main capabilities found in the source code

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

## Academic Project

This project was developed collaboratively as a university course project. The repository is shared here as part of a personal technical portfolio; individual contributions should be described accurately and credited to the team.

## Original Project Source

- [AppMancing — original repository](https://github.com/muhiban12/AppMancing)
- [Latest source commit (January 7, 2026)](https://github.com/muhiban12/AppMancing/commit/857702fbd4aa5b530e952414ab29dc28fa40e1dd)

---

**Mancinginn** — a digital space for anglers and fishing-spot communities.
