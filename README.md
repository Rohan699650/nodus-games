# 🎮 Nodus Games – Multi-Game Browser Gaming Platform

<p align="center">
  <strong>A Modular Browser Gaming Platform with Real-Time Gameplay, Analytics & Administration</strong>
</p>

---

## 🚀 1. Project Overview

**Nodus Games** is a reusable, server-authoritative browser gaming platform developed at **Packthru Engineering & Technologies Pvt. Ltd.**

It is designed as a multi-game platform where different browser games operate on shared infrastructure for authentication, gameplay, multiplayer sessions, analytics, and administration.

The platform follows a modular monorepo architecture, separating frontend applications, backend services, reusable packages, and individual game implementations.

### 🎯 Key Objectives

- Build a reusable platform supporting multiple browser games.
- Maintain server-side authority over game rules and gameplay state.
- Provide authentication, player accounts, and multiplayer lobby management.
- Integrate analytics using PostHog and Google Analytics 4.
- Provide an administrative console for monitoring users, games, and platform activity.
- Support cloud deployment and continuous integration.

[Nodus Games](qa.nodusgames.com)

## 🛠️ 2. Technology Stack

| Category | Technologies |
|---|---|
| Programming Languages | TypeScript, JavaScript, SQL, HogQL |
| Runtime | Node.js 24 |
| Frontend | SvelteKit 2, Svelte 5 |
| Backend | Fastify 5, Node.js |
| Database | PostgreSQL, Neon |
| ORM | Prisma 6 |
| Game Rendering | Three.js, PixiJS v8, HTML, CSS |
| Audio | Howler.js |
| Analytics | PostHog, Google Analytics 4 |
| Authentication | JWT, Argon2, Google OAuth, Discord OAuth, Facebook OAuth |
| Validation | Zod |
| Monorepo | pnpm, Turborepo |
| Testing | Vitest, Playwright, happy-dom |
| DevOps | Docker, GitHub Actions, GitHub Container Registry |
| Cloud | Azure Container Apps, Azure Static Web Apps |

## 🏗️ 3. System Architecture

The platform follows a modular client-server architecture with a strict separation between client-side interfaces and server-side game logic.

### Main Applications

**1. Player Portal – `apps/web`**

The player-facing application provides:

- Game catalog and dashboard.
- Player registration and login.
- User profile and account management.
- Game launching and gameplay interfaces.
- Game audio and visual rendering.
- Analytics event tracking.

**2. Admin Console – `apps/admin`**

The administrative application provides:

- Admin dashboard and overview.
- User management and player inspection.
- Match and lobby monitoring.
- Staff roles and access control.
- Audit logs.
- Analytics dashboards and reporting.

**3. Backend API – `apps/server`**

The backend is built using Fastify and provides:

- Authentication and profile APIs.
- Game session management.
- Multiplayer lobby management.
- Server-side game execution.
- Wallet and monetization-related APIs.
- Analytics APIs and integrations.
- Administrative services.

**4. Shared Packages – `packages/`**

Reusable packages provide common functionality across the platform, including:

- Game engine and rules execution.
- Game SDK and client communication.
- Game lifecycle management.
- Platform adapters.
- Shared UI components.
- Rendering utilities.
- Common types and interfaces.

## ⚙️ 4. Core Platform Features

### 👤 Player Management and Authentication

- Email and password-based registration.
- Email OTP verification.
- Password hashing and validation.
- JWT-based authentication.
- Refresh token management.
- Google, Discord, and Facebook OAuth integrations.
- Guest player sessions.
- Player profile and account management.

### 🎮 Game Management

- Modular game registration and launching.
- Server-authoritative game execution.
- Client-server communication through REST APIs.
- Game session creation and management.
- Multiplayer lobby functionality.
- Real-time updates using Server-Sent Events (SSE).
- Bot-driven gameplay and turn timers.

### 📊 Analytics and Tracking

- PostHog integration for product analytics.
- Google Analytics 4 integration.
- Player behaviour tracking.
- Game engagement and telemetry.
- Audience and device analytics.
- Retention and funnel analysis.
- Background analytics synchronization.

### 🔐 Administrative Management

- Role-based access control (RBAC).
- User and match management.
- Lobby monitoring.
- Audit logs.
- Analytics dashboards.
- Data source and synchronization monitoring.

## 🕹️ 5. Games Available on the Platform

The platform supports multiple game implementations through reusable game-engine packages.

| Game | Description | Implementation Status |
|---|---|---|
| High Low Race | A prediction-based game where players predict whether the next card will be higher or lower. | Implemented v1 |
| Shape Number Puzzle | A puzzle game involving number and shape-based gameplay. | Playable v1, ongoing development |
| Tic-Tac-Toe | Used as an internal validation game. | Internal validation |
| Reference Game | Used for testing game-engine rules and architecture. | Internal reference |

## 📈 6. Admin Console and Analytics Dashboards

One of the major areas of development was the Admin Analytics Console.

The console brings together platform data and external analytics sources to provide insights into player activity, game performance, audience behaviour, and data synchronization.

### Analytics Modules

**1. Behaviour Dashboard**

- Active users and sessions.
- Page and game activity.
- Game funnels.
- Popular pages.
- Player activity trends.

**2. Audience and Technology Dashboard**

- Geographic distribution.
- Country and city breakdowns.
- Device categories.
- Operating system distribution.
- Browser analytics.

**3. Game Telemetry Dashboard**

- Game activity and telemetry.
- Registered player match aggregation.
- Guest match aggregation.
- PostHog tracking coverage.
- Game data reconciliation.

**4. Player Lifecycle Dashboard**

- Player lifecycle stages.
- Player distribution and activity.
- Player directory.
- Paginated user records.
- Individual player drill-down views.

**5. Data Sources and Sync Health Dashboard**

- PostHog and GA4 source monitoring.
- Source health indicators.
- Analytics synchronization status.
- Sync job controls.
- Cache inspection.
- Data comparison and telemetry charts.

**6. Shared Analytics Components**

- Reusable analytics filter bar.
- Date-range filtering.
- Shared dashboard components.
- Admin navigation and overview improvements.

## 👨‍💻 7. My Role and Development Contributions

During my work on the Nodus Games platform, I contributed across multiple areas of the project, including **game-related workflows, frontend development, backend APIs, analytics integrations, performance optimization, and testing**.

My work involved understanding the overall gaming platform, working with its different modules, developing administrative features, integrating external services, and improving the way platform data is processed and presented.

### 🎮 A. Game Development and Platform Integration

Alongside administrative and analytics development, I also worked with game-related modules and platform workflows.

- Worked with the platform's game modules and understood their gameplay flows and integration requirements.
- Worked around game session data and game-related backend workflows.
- Gained experience with game-client and backend communication.
- Worked on game telemetry and match-related data aggregation.
- Participated in testing, debugging, and validating game-related functionality.
- Worked with the shared platform architecture connecting games with common services.

### 💻 B. Frontend Development – Admin Console

Worked on developing and improving multiple analytics dashboards using SvelteKit and Svelte 5.

Key contributions:

- Developed the User Behaviour Dashboard to display user activity, sessions, game funnels, and engagement trends.
- Built the Audience and Technology Dashboard to visualize geographic, device, browser, and operating system distributions.
- Developed the Data Sources and Sync Health Dashboard to monitor PostHog and GA4 integrations, synchronization status, and analytics cache information.
- Implemented the Game Telemetry Dashboard to display game-level analytics and tracking coverage.
- Developed the Player Lifecycle Dashboard to visualize player stages and activity.
- Implemented user drill-down views for inspecting individual player information.
- Created reusable analytics UI components, including `AnalyticsFilterBar.svelte`.
- Improved admin navigation, overview pages, and shared dashboard interfaces.

### ⚙️ C. Backend Development and API Integration

Worked on backend analytics services and API integrations using TypeScript and Fastify.

Key contributions:

- Developed modular analytics services for Behaviour, Audience, Data Sources, Game Telemetry, and Player Lifecycle.
- Implemented and integrated analytics API routes into the admin backend.
- Created shared TypeScript contracts and analytics registry definitions.
- Integrated backend services with PostHog and Google Analytics 4.
- Implemented analytics queries using PostHog HogQL.
- Integrated the Google Analytics 4 Data API to retrieve reporting information.
- Improved analytics aggregation for registered players and guest matches.
- Worked on connecting backend analytics data with the Admin Console dashboards.

### 📊 D. PostHog and Google Analytics Integration

Worked on integrating external analytics platforms to collect and retrieve product usage information.

**PostHog:**

- Implemented HogQL-based analytics queries.
- Worked with user, session, behaviour, and funnel-related analytics.
- Improved geographic analytics using `person_id` alignment.
- Added support for PostHog personal API key configuration.
- Integrated PostHog data into the administrative analytics services.

**Google Analytics 4:**

- Integrated the GA4 Data API.
- Worked on retrieving analytics reports from GA4.
- Implemented data synchronization with backend analytics services.
- Connected GA4 reporting data with the Admin Console.

### 🚀 E. Performance Optimization and Caching

Worked on improving the performance and reliability of analytics data retrieval.

Key contributions:

- Implemented cache-first analytics service workflows.
- Moved expensive external analytics queries away from direct API request handling.
- Integrated analytics synchronization with the background worker.
- Worked with PostgreSQL-backed `AnalyticsCache` storage.
- Implemented manual refresh and cache-bypass handling.
- Improved synchronization scheduling and failure handling.
- Worked on identity coverage and analytics data consistency.

### 🧪 F. Testing and Debugging

Worked on automated testing and debugging across analytics modules.

Key contributions:

- Created and updated Vitest test suites for analytics services.
- Added tests for Audience, Behaviour, Game Telemetry, and Player Lifecycle modules.
- Worked on analytics scheduler testing.
- Fixed TypeScript build issues.
- Resolved telemetry date-boundary discrepancies.
- Improved geographic analytics alignment.
- Fixed date-range-based data source failure count calculations.
- Tested cache-hit and synchronization status behaviour.

## 🔌 8. Backend and API Architecture

The backend uses Fastify 5 to expose REST APIs and Server-Sent Events for real-time communication.

### Main Backend Modules

| Module | Responsibility |
|---|---|
| Auth | Registration, login, OTP, OAuth, and session management |
| Profile | Player profile management |
| Play | Game execution and session management |
| Lobby | Multiplayer lobby and live session updates |
| Wallet | Player wallet functionality |
| Monetization | Monetization-related services |
| Analytics Proxy | First-party analytics proxy |
| Admin | Administrative APIs and management |
| Admin Analytics | Analytics services and reporting |

### Analytics API Services

The analytics implementation is organized into separate services:

- `analytics-behaviour.service.ts`
- `analytics-audience.service.ts`
- `analytics-sources.service.ts`
- `analytics-game.service.ts`
- `analytics-lifecycle.service.ts`
- `analytics-sync.service.ts`
- `ga4-sync.service.ts`

This modular approach makes analytics functionality easier to maintain, test, and extend.

## 🗄️ 9. Database Architecture

The platform uses PostgreSQL hosted on Neon, with Prisma as the ORM.

The database stores information related to:

- Users and player profiles.
- Authentication and refresh tokens.
- Game sessions and command logs.
- Multiplayer lobbies and player seats.
- Match results and player statistics.
- Wallet accounts and transactions.
- Admin users and sessions.
- Audit logs.
- Analytics cache and snapshots.
- Analytics synchronization jobs and runs.

The analytics services use PostgreSQL-backed caching to reduce repeated requests to external analytics providers.

## 🔗 10. External Integrations

| Integration | Purpose |
|---|---|
| PostHog | Product analytics and user behaviour tracking |
| Google Analytics 4 | Website and player activity analytics |
| Google Identity Services | Google authentication |
| Discord OAuth | Discord authentication |
| Facebook Graph API | Facebook authentication |
| SMTP / Nodemailer | Email verification and password-related emails |
| Neon PostgreSQL | Cloud-hosted database |
| Azure | Application hosting and deployment |

## ☁️ 11. Deployment and DevOps

The platform uses Docker, GitHub Actions, GitHub Container Registry, and Microsoft Azure for deployment and continuous integration.

### Deployment Infrastructure

- **Backend API:** Containerized using Docker and deployed through Azure Container Apps.
- **Player Portal:** Built as a static SvelteKit application and deployed through Azure Static Web Apps.
- **Database:** Hosted on Neon PostgreSQL.
- **Container Registry:** GitHub Container Registry (GHCR).
- **CI/CD:** GitHub Actions.

### CI/CD Workflows

The repository includes workflows for:

- Automated dependency installation.
- TypeScript type checking.
- Linting and dependency validation.
- Automated tests.
- Frontend build verification.
- Client bundle security checks.
- Docker image builds.
- API deployment.
- Player portal deployment.

## 🧪 12. Testing and Quality Assurance

The project uses automated testing and static analysis to maintain code quality.

**Vitest**

Used for unit and integration testing across backend services, shared packages, and frontend functionality.

**Playwright**

Used for end-to-end browser testing and layout verification.

**TypeScript**

Provides static type checking across the monorepo.

**ESLint and Dependency Cruiser**

Used for code quality, dependency validation, and enforcing client-server architecture boundaries.

## 🧠 13. Technical Challenges and Engineering Concepts

Some of the major engineering concepts used across the platform include:

1. **Server-Authoritative Game Architecture:** Keeping game rules and sensitive gameplay state on the backend rather than exposing them to the browser.

2. **Real-Time Communication:** Using Server-Sent Events to provide live lobby updates and session synchronization.

3. **Analytics Data Integration:** Combining data from PostHog, GA4, and PostgreSQL for administrative reporting.

4. **Background Processing:** Moving expensive analytics synchronization tasks to a dedicated worker.

5. **Caching and Performance:** Using PostgreSQL-backed analytics caching to reduce repeated external API requests.

6. **Modular Monorepo Architecture:** Organizing applications and reusable packages to support multiple games and shared platform services.

7. **Cloud Deployment:** Using Docker, GitHub Actions, GHCR, and Azure for automated builds and deployment.

## 🔮 14. Future Improvements

Potential areas for further development include:

- Completing remaining game UI features.
- Adding additional browser games.
- Implementing production-ready third-party gaming portal adapters.
- Improving distributed session management.
- Expanding analytics dashboards and reporting.
- Adding dedicated automated deployment for the Admin Console.
- Expanding internationalization support.
- Increasing automated test coverage.

## 📚 15. Project Resources and Documentation

Additional project-related materials, supporting documentation, and available resources can be accessed through the Google Drive folder below.

📁 **Project Resources:**  
[Open Nodus Games Project Resources](https://drive.google.com/drive/folders/1IVpFnJitOLcA6q9qOsVLxYrECx2uQeVY?usp=sharing)

> 🔒 **Access Request:** Some resources may require permission to view. If you would like to access the folder and cannot open it, please send an access request through Google Drive. Access will be provided where appropriate.

## 🎓 16. Skills and Experience Gained

Working on the Nodus Games platform provided practical experience in:

- Full-stack application development.
- TypeScript and modern JavaScript development.
- SvelteKit and Svelte 5.
- Node.js and Fastify backend development.
- REST API development and integration.
- PostgreSQL and Prisma ORM.
- Browser game platform architecture.
- Game-related workflows and integration.
- PostHog and Google Analytics 4 integrations.
- HogQL-based analytics queries.
- Data synchronization and caching.
- Background workers and scheduled jobs.
- Vitest automated testing.
- Git and collaborative development.
- Docker and Azure deployment workflows.
- Modular monorepo architecture.

## 📌 17. Project Information

| Attribute | Details |
|---|---|
| Project Name | Nodus Games Platform |
| Organization | Packthru Engineering & Technologies Pvt. Ltd. |
| Project Type | Multi-Game Browser Gaming Platform |
| Architecture | Full-Stack TypeScript Monorepo |
| Frontend | SvelteKit 2, Svelte 5 |
| Backend | Node.js, Fastify 5 |
| Database | PostgreSQL (Neon), Prisma |
| Analytics | PostHog, Google Analytics 4 |
| Cloud | Microsoft Azure |
| Development Areas | Game-related workflows, Frontend, Backend APIs, Analytics, Integrations, Testing |

---

<p align="center">
  <strong>Developed and maintained through collaborative engineering at Packthru Engineering & Technologies Pvt. Ltd.</strong>
</p>

<p align="center">
  <sub>This README documents the overall Nodus Games platform, its architecture, technologies, and features, alongside my contributions across game-related workflows, application development, analytics, integrations, optimization, and testing.</sub>
</p>
