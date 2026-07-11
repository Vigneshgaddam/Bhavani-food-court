# Bhavani Food Court

Bhavani Food Court is a restaurant and fresh chicken ordering platform with customer, admin, rider, and kitchen experiences.

## Tech Stack

- Frontend: Next.js + TypeScript + Tailwind CSS
- Backend: NestJS or Express.js
- Database: PostgreSQL + Prisma ORM
- Auth: Firebase Authentication (OTP)
- Storage: Firebase Storage
- Notifications: Firebase Cloud Messaging
- Payments: Cashfree
- Maps: Google Maps Platform

## Project Structure

- apps/web - Customer web app
- apps/admin - Admin dashboard
- apps/rider - Rider panel
- apps/kitchen - Kitchen/staff panel
- backend - API server
- packages/ui - Shared UI components
- packages/types - Shared types
- packages/utils - Shared utilities
- prisma - Prisma schema and migrations
- docs - Documentation
- .github/workflows - CI/CD pipelines

## Getting Started

1. Install dependencies: npm install
2. Start the development environment: npm run dev
3. Build the project: npm run build

## Deployment

- MVP: Firebase Hosting
- Production: DigitalOcean + Nginx + PM2
