# Admin Frontend Architecture

The StarHire admin frontend is a Next.js application for administrators and platform operators.

## Responsibilities

- Render administrative dashboards and management pages
- Manage users, companies, recruiters, listings, applications, events, forums, payments, and reviews
- Communicate with the backend through HTTP APIs
- Establish Socket.IO connections for real-time chat and platform updates
- Present analytics and operational information

## Application Flow

```text
Administrator Browser
    │
    ├── Next.js Admin Application
    │       ├── HTTP requests ─────► StarHire Backend API
    │       └── Socket.IO ──────────► Chat WebSocket Gateway
    │
    └── Renders administrative features
```

The backend remains responsible for business logic, authentication, persistence, and integrations with services such as MySQL, AWS S3, Stripe, Twilio, and email.

## Related Documentation

- [WebSocket and instant messaging](./websocket.md)
- [StarHire backend](https://github.com/StarHire-x/starhire-backend)
- [StarHire client frontend](https://github.com/StarHire-x/starhire-frontend-client)
