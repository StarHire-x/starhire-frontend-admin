# StarHire Frontend Admin

The StarHire administration portal for managing the platform and monitoring its operations.

The admin portal is built with Next.js and communicates with the StarHire NestJS backend through HTTP APIs and Socket.IO for real-time features.

## Tech Stack

- Next.js 13
- React 18
- JavaScript
- PrimeReact and PrimeFlex
- Socket.IO Client
- NextAuth
- FullCalendar
- Chart.js
- Chat UI Kit

## Prerequisites

- Node.js
- npm
- A running instance of the [StarHire backend](https://github.com/StarHire-x/starhire-backend)

## Installation

```bash
git clone https://github.com/StarHire-x/starhire-frontend-admin.git
cd starhire-frontend-admin
npm install
```

## Running the Application

Start the development server:

```bash
npm run dev
```

The admin portal runs at:

```text
http://localhost:3000
```

Other available commands:

```bash
# Build the application
npm run build

# Start the production build
npm run start

# Run linting
npm run lint
```

## Backend Connection

The admin portal connects to the StarHire backend for administration, user management, job listings, applications, companies, recruiters, events, forums, payments, commissions, reviews, and other platform operations.

Run the backend locally at:

```text
http://localhost:8080
```

Configure the API and WebSocket URLs according to the environment used by the application. Do not commit credentials or private configuration values to the repository.

## WebSocket Communication

Real-time features use Socket.IO. The admin portal establishes a WebSocket connection with the NestJS backend's WebSocket gateway for real-time communication, including chat and platform updates.

```text
Admin Portal
      │
      ├── HTTP/REST ───────► NestJS Backend API
      │
      └── Socket.IO ───────► WebSocket Gateway
```

The Socket.IO client and server should use compatible versions.

## Main Features

- Administrative dashboard
- User and account management
- Job listing management
- Job application management
- Recruiter and company management
- Event and registration management
- Forum management
- Chat and real-time messaging
- Payment, invoice, and commission management
- Reviews and support tickets
- Dashboard analytics

## Project Structure

The application follows the Next.js application structure. Admin pages, components, and feature-specific code are organized within the project source directories.

Refer to the repository source code for the latest route, component, and feature organization.

## Deployment

Build the application before deployment:

```bash
npm run build
npm run start
```

Ensure that the deployed admin portal can reach the deployed backend through both HTTP and Socket.IO connections. Configure the backend CORS settings to allow the deployed admin origin.

## Related Repositories

- [StarHire Backend](https://github.com/StarHire-x/starhire-backend)
- [StarHire Frontend Client](https://github.com/StarHire-x/starhire-frontend-client)


## Documentation

- [Frontend architecture](./docs/architecture.md)
- [WebSocket and instant messaging](./docs/websocket.md)
- [StarHire backend](https://github.com/StarHire-x/starhire-backend)
- [StarHire client frontend](https://github.com/StarHire-x/starhire-frontend-client)
