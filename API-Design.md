# API Design

[Home](Home) · [Product Requirements](Product-Requirements-Document) · [Tech Stack](Tech-Stack) · [Data Structures](Data-Structures)

## Overview

The Weekender server exposes a REST API at `http://localhost:3001` during local development. Protected browser requests include the HTTP-only authentication cookie with `credentials: "include"`.

Example success response:

```json
{
  "id": 3,
  "firstName": "Gabriel",
  "lastName": "Thornburgh",
  "email": "user@example.com"
}
```

Example error response:

```json
{
  "error": "Actionable error message"
}
```

## Users and Authentication

| Method | Route | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/users/register` | Public | Create an account |
| `POST` | `/users/login` | Public | Verify credentials and set the auth cookie |
| `POST` | `/users/logout` | Required | Clear the auth cookie |
| `GET` | `/users/profile` | Required | Return the current user |
| `PATCH` | `/users/profile` | Required | Update profile information or password |

### Login Body

```json
{
  "email": "user@example.com",
  "password": "your-password"
}
```

## Groups

| Method | Route | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/groups/create` | Required | Create a group and owner membership |
| `GET` | `/groups` | Required | List the current user's groups |
| `GET` | `/groups/:id` | Member | Return group details and members |
| `POST` | `/groups/join` | Required | Join with an invite code |
| `GET` | `/groups/invite/:inviteCode` | Public | Validate and preview an invitation |
| `POST` | `/groups/invite/:inviteCode` | Required | Join through an invitation URL |
| `DELETE` | `/groups/:id/members/:memberId` | Owner | Remove a member |

### Create Group Body

```json
{
  "name": "Weekend Crew"
}
```

### Join Group Body

```json
{
  "inviteCode": "AFDB03"
}
```

## Events

| Method | Route | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/groups/:id/events` | Authorized member | Create an event proposal |
| `GET` | `/groups/:id/events` | Member | List group events and close expired proposals |
| `PATCH` | `/groups/:groupId/events/:eventId` | Authorized role | Edit an event |
| `DELETE` | `/groups/:groupId/events/:eventId` | Authorized role | Delete or cancel an event |
| `POST` | `/groups/:groupId/events/:eventId/vote` | Member | Insert or update the member's vote |

### Create Event Body

```json
{
  "title": "Outdoor Concert",
  "startDate": "2026-09-12T19:00:00.000Z",
  "endDate": null,
  "location": "Atlanta, GA",
  "description": "Live music in the park",
  "eventImageUrl": "https://example.com/event.jpg",
  "votingEnds": "2026-09-10T23:59:00.000Z",
  "ticketmasterId": null,
  "googleMapsApiId": null,
  "latitude": 33.749,
  "longitude": -84.388
}
```

### Vote Body

```json
{
  "vote": true
}
```

## Ticketmaster Search

| Method | Route | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/ticketmaster/events?city=&keyword=&page=` | Member | Search Ticketmaster events |

The server protects the Ticketmaster API key, forwards validated search parameters to Ticketmaster, normalizes the results, and returns them to the client.

## Status Codes

| Status | Meaning |
| --- | --- |
| `200` | Successful read or update |
| `201` | Resource created |
| `400` | Invalid request or validation failure |
| `401` | Authentication required or invalid |
| `403` | Authenticated but not authorized |
| `404` | Resource not found |
| `409` | Duplicate membership, event, or other conflict |
| `500` | Unexpected server error |

## Authorization Rules

- Public routes never expose private group data.
- Authentication middleware identifies the current user from the secure cookie.
- Membership middleware verifies access to the requested group.
- Ownership middleware protects owner-only actions.
- Event and member IDs must be verified as belonging to the group in the route.

## Validation Rules

- Required strings cannot contain only whitespace.
- `endDate` may be empty or `null`; when supplied, it must be after `startDate`.
- `votingEnds` must occur before `startDate`.
- `eventImageUrl` must be a valid URL when supplied.
- A vote must be a Boolean value.
- Invite codes are normalized before lookup.

