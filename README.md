# Mancinginn — Fishing Community & Spot Booking App

Mancinginn is a collaborative university project focused on the fishing community. It explores how digital services can help anglers discover fishing spots, book seats, join fishing events, and interact with a wider fishing community.

This repository preserves **two project iterations** from the team's collaborative work. They are kept separately because their folder structures and implementation details differ; they have not been merged into one runnable application.

## Project Iterations

### 1. AppMancing — root directory

The root directory contains the project iteration sourced from [muhiban12/AppMancing](https://github.com/muhiban12/AppMancing).

It includes a React Native / Expo mobile application and a Node.js / Fastify backend. Its features cover fishing-spot discovery and management, seat booking, events and tournaments, community feeds, reviews, notifications, owner tools, and administration.

### 2. mancingbaru — `versions/mancingbaru/`

The `versions/mancingbaru/` directory preserves the later iteration sourced from [muhiban12/mancingbaru](https://github.com/muhiban12/mancingbaru).

It has a clearer frontend/backend separation:
- `frontend/` — Expo, React Native, and TypeScript application.
- `backend/` — Node.js / Fastify API, controllers, middleware, and routes.

The two iterations are retained side by side for comparison and project-history documentation. They are **not intended to be installed or run from the repository root as one combined app**.

## Technology

| Area | Technologies |
| --- | --- |
| Mobile | React Native, Expo, TypeScript |
| Navigation | Expo Router |
| Backend | Node.js, Fastify |
| Database | MySQL |
| Authentication | JWT, bcryptjs |
| API communication | Axios |

The exact dependencies and setup instructions for each iteration are defined in their respective package manifests and README files.

## Repository Layout

```text
.
├── app/                       # AppMancing mobile application
├── backend/                   # AppMancing backend
├── assets/
├── components/
├── constants/
├── hooks/
├── service/
├── types/
├── utils/
└── versions/
    └── mancingbaru/
        ├── frontend/           # Later Expo / React Native app
        └── backend/            # Later API implementation
```

## Getting Started

Choose **one iteration** to work with. Do not mix files or dependencies between the root project and `versions/mancingbaru/`.

For the later iteration, follow its own documentation and package manifests:
- [mancingbaru README](versions/mancingbaru/README.md)
- [Frontend package.json](versions/mancingbaru/frontend/package.json)
- [Backend package.json](versions/mancingbaru/backend/package.json)

Before running either version, configure the required database, API URL, and authentication environment variables locally. Never commit real credentials, private environment files, or production secrets.

## Credits & Project Context

Mancinginn is a collaborative university project developed as part of a team assignment. The two iterations preserved here originated from the team's repositories [muhiban12/AppMancing](https://github.com/muhiban12/AppMancing) and [muhiban12/mancingbaru](https://github.com/muhiban12/mancingbaru).

This repository is part of my academic portfolio and documents collaborative work. Contributions should be attributed to the respective team members.

---

**Mancinginn** — a digital space for anglers and fishing-spot communities.
