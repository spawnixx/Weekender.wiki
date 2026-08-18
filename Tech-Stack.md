# Tech Stack

[Home](Home) · [Product Requirements](Product-Requirements-Document) · [MVP Features](MVP-Features) · [API Design](API-Design)

Weekender is a full-stack JavaScript application with a React client, an Express REST API, and a PostgreSQL database.

## Frontend

| Technology | Purpose |
| --- | --- |
| React | Component-based user interface |
| Vite | Development server and production build tooling |
| React Router DOM | Client-side routes and protected views |
| Context API | Shared authentication state |
| Tailwind CSS | Responsive utility-first styling |
| shadcn/ui | Accessible interface components |
| React Hook Form | Form state and submission handling |
| Zod | Client-side input validation |
| Lucide React | Interface icons |

## Backend

| Technology | Purpose |
| --- | --- |
| Node.js | JavaScript runtime |
| Express | REST API, middleware, and route handling |
| PostgreSQL | Relational data storage |
| node-postgres (`pg`) | Parameterized database queries |
| bcrypt | Password hashing and verification |
| Zod | Server-side request validation |
| CORS | Approved client-origin access |

## External Services

| Service | Purpose |
| --- | --- |
| Ticketmaster Discovery API | Search and import local event information |
| Google Maps Platform | Place identifiers, coordinates, and map-based event location display |

## Authentication

- Passwords are hashed before storage.
- Login creates an HTTP-only authentication cookie.
- The client includes credentials in protected API requests.
- Authentication, membership, and ownership are enforced by server middleware.
- Authentication secrets and API keys are stored in environment variables.

## Local Development

| Service | Default address |
| --- | --- |
| React client | `http://localhost:5173` |
| Express API | `http://localhost:3001` |
| PostgreSQL | Configured through `DATABASE_URL` |

### Server Environment

```env
DATABASE_URL=postgresql://username:password@localhost:5432/weekender
SESSION_SECRET=replace_with_a_secure_secret
TICKETMASTER_API_KEY=your_ticketmaster_api_key
CLIENT_URL=http://localhost:5173
PORT=3001
```

### Client Environment

```env
VITE_GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

`VITE_` variables are exposed to the browser. The Google Maps key must be restricted by allowed domains and by the specific Maps APIs used by Weekender.

## Development Tools

- Git and GitHub
- Postman
- pgAdmin
- Visual Studio Code
- npm
- ESLint

## Related Pages

- [MVP Features](MVP-Features)
- [Data Structures](Data-Structures)
- [API Design](API-Design)

