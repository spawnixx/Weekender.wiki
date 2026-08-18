<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Weekender Product Requirements Document</h1>

| Project information | Details                    |
| ------------------- | -------------------------- |
| Product             | Weekender                  |
| Owner               | Gabriel Thornburgh         |
| Status              | MVP in development         |
| Platform            | Responsive web application |
| Target release      | Portfolio-ready MVP        |
| Last updated        | August 17, 2026            |

> **TL;DR:** Weekender gives groups one place to discover or create local events, vote on proposals, and turn popular ideas into confirmed plans.

## Related Documentation

Use this PRD as the product-level source of truth. Detailed implementation notes, diagrams, and screenshots should remain on their dedicated wiki pages.

* [Tech Stack]()
* [MVP Features]()
* [Mock Designs]()
* [User Flow]()
* [Data Structures]()
* [API Design]()

---

## 1. Problem Alignment

### The Problem

Planning a group outing is fragmented. Event links are shared across different messages, preferences are expressed informally, and no one has a reliable view of what the group actually agreed to do.

The person organizing an outing often has to:

* Gather event ideas from several places
* Repeatedly share event details
* Ask each person for their availability or opinion
* Interpret reactions, messages, and silence
* Decide manually whether the group has reached an agreement

This creates unnecessary coordination work for organizers and uncertainty for group members.

### Why This Matters

People may want to spend time together but abandon plans because reaching a decision becomes too complicated. A shared planning space reduces the effort required to move from “we should do something” to a confirmed event.

### What Weekender Is Not Solving

The MVP is not intended to provide:

* Ticket purchasing or payment processing
* Venue reservations
* Transportation coordination
* Direct messaging
* A public social-media feed
* Native mobile applications

### High-Level Approach

Weekender creates a private planning workspace for each group. Members can review consistent event details, vote before a deadline, and see proposals move through `proposed`, `confirmed`, and `closed` states.

Users can create custom events or discover local events through Ticketmaster. Google Maps supports recognizable event locations and future map-based views. Group roles determine which actions each user can perform.

### Target Users

#### Group Organizer

Wants to collect event ideas and reach a decision without repeatedly asking everyone for an answer.

#### Group Member

Wants to quickly understand a proposed event, express interest, and see what the group has decided.

#### Event Seeker

Wants to discover relevant activities nearby without leaving the group-planning experience.

### Goals and Success Measures

| Goal                         | Success measure                                  |
| ---------------------------- | ------------------------------------------------ |
| Simplify group planning      | A user can create a group, invite members, and propose an event without outside assistance. |
| Make group decisions clear | Members can immediately identify an event’s status, voting deadline, vote totals, and their current vote. |
| Encourage participation      | A member can review an event and cast or change a vote in three actions or fewer. |
| Reduce organizer workload      | Event information, member responses, and the final decision remain available in one shared location. |
| Support event discovery       | Users can search for a local event and add it to their group without manually re-entering its details. |
| Provide a dependable experience | All critical user flows pass acceptance testing without high-severity errors. |



---

## 2. Solution Alignment

### Experience Principles

* **Decision first:** The current outcome and next available action should always be clear.
* **Low-friction participation:** Joining a group and voting should require minimal effort.
* **Visible accountability:** Roles, votes, deadlines, and statuses should be understandable at a glance.
* **Progressive complexity:** Core planning must work without advanced maps, calendars, or real-time features.
* **Trustworthy by default:** Private membership and owner-only actions must be enforced by the server.

### MVP Requirements

#### P0: Authentication and User Accounts

* [x] Users can register with a unique email address.
* [x] Users can log in and log out.
* [x] Authentication uses HTTP-only cookies.
* [x] A valid session persists after a page refresh.
* [x] Users can view and update their profile.
* [ ] Production cookie, CORS, and session settings are verified after deployment.

#### P0: Group Management

* [x] Authenticated users can create a group.
* [x] The creator becomes the group owner.
* [x] Each group receives a unique invite code.
* [x] Users can join through an invite code or invite link.
* [x] Users can view only groups they belong to.
* [x] Owners can remove members.
* [x] Members can voluntarily leave a group.

#### P0: Roles and Authorization

* [x] Groups support `owner` and `member` roles.
* [x] Protected actions validate membership on the server.
* [x] Owner-only actions validate ownership on the server.
* [x] The final product rules determine whether members can propose events.

#### P0: Event Proposals

* [x] Authorized users can create custom events.
* [x] Events include a title, start date, location, voting deadline, and status.
* [x] Events may include an end date, description, image, coordinates, and external API identifiers.
* [x] The client and server validate event dates and required fields.
* [x] Authorized users can edit, cancel, or delete an event.

#### P0: Event Voting

* [x] A member can vote yes or no on a proposed event.
* [x] Each member has only one current vote per event.
* [x] A member can change an existing vote.
* [x] Vote totals and the member’s selected vote are displayed.
* [x] Vote results and status update immediately across active clients.

#### P0: Event Lifecycle

* [x] Events are categorized as `proposed`, `confirmed`, or `closed`.
* [x] Expired voting periods are closed automatically.
* [x] An event becomes confirmed immediately when its voting rule is satisfied.

#### P1: Ticketmaster Discovery

* [x] Ticketmaster data is normalized into the Weekender event structure.
* [x] Users can search by city and keyword.
* [x] Search results show the event image, date, time, and location.
* [x] Users can move through paginated results.
* [x] Users can add a Ticketmaster event to a group.
* [x] The same Ticketmaster event cannot be added to the same group twice.

#### P1: Google Maps

* [x] Events can store a Google Maps place identifier, latitude, and longitude.
* [x] Event details can display a location on a map.
* [x] Missing or rejected map requests do not prevent event details from loading.
* [x] The browser key is restricted by allowed domains and enabled Google Maps APIs.
* [ ] `VITE_GOOGLE_MAPS_API_KEY` is configured in each deployment environment.

#### P1: Responsive and Accessible Interface

* [x] Critical flows are usable at supported mobile and desktop widths.
* [ ] All controls have visible hover, focus, disabled, loading, and error states.
* [ ] Keyboard users can complete the critical flows.
* [ ] Meaning is not communicated by color alone.
* [ ] Text and controls meet WCAG 2.1 AA contrast targets.

### Key [User Flow]()s

#### Create a Group and Invite Members

1. An authenticated user creates a group and becomes its owner.
2. Weekender generates an invite code and shareable link.
3. A recipient opens the invitation.
4. If necessary, the recipient registers or logs in.
5. Weekender resumes the pending invitation and joins the user to the group.
6. The new member lands in the group workspace.

#### Propose and Vote on an Event

1. An authorized user creates a custom event or selects a Ticketmaster result.
2. Weekender validates the event and saves it as proposed.
3. Members review its details and voting deadline.
4. Each member casts or changes a yes/no vote.
5. Weekender updates the totals and evaluates the confirmation rule.
6. The event becomes confirmed when the rule is met or closed when voting expires.

#### Review Group Plans

1. A member opens the group page.
2. Weekender displays proposed, confirmed, and closed events separately.
3. The member can review event details, vote status, participants, and location.
4. The interface shows only actions permitted by the member’s role.

### Designs and Technical References

* Interface mockups: [[Mock Designs]()](Mock-Designs)
* User journeys: [[User Flow]()](User-Flow)
* Database schema: [[Data Structures]()](Data-Structures)
* REST endpoints: [[API Design]()](API-Design)
* Libraries, frameworks, and integrations: [[Tech Stack]()](Tech-Stack)

### Non-Functional Requirements

| Area           | Requirement                                                                                                                             |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Security       | Passwords are hashed. Authentication uses secure HTTP-only cookies. Every protected action verifies membership and role on the server.  |
| Privacy        | Users can access only groups they belong to. Secrets and unrestricted API keys are never committed.                                     |
| Reliability    | Database rules prevent duplicate memberships, votes, and imported events.                                                               |
| Performance    | Primary group and event pages should become usable within two seconds on a typical broadband connection, excluding third-party outages. |
| Accessibility  | Critical controls are labeled, keyboard accessible, and not differentiated by color alone.                                              |
| Error handling | Third-party API failures produce a recoverable message without corrupting saved group data.                                             |

### Open Issues and Key Decisions

| Topic                   | Current direction                                                                                        | Status          |
| ----------------------- | -------------------------------------------------------------------------------------------------------- | --------------- |
| Who can propose events? | Compare owner-only proposals with member proposals plus owner moderation controls.                       | Decided         |
| No votes                | Display them clearly and decide whether they block confirmation or only communicate sentiment.           | Decided         |
| Real-time updates       | Refresh event data immediately after mutations for MVP; evaluate WebSockets or server-sent events later. | Decided for MVP |
| Authentication          | Use HTTP-only cookies instead of storing authentication tokens in `localStorage`.                        | Decided         |
| Ticketmaster duplicates | Persist the Ticketmaster ID and reject duplicates within the same group.                                 | Closed          |

---

## 3. Launch Readiness

### Milestones

| Milestone          | Exit criteria                                                                                                              | Status      |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------- | ----------- |
| Core MVP           | Authentication, groups, proposals, voting, and event states work without critical authorization or data-integrity defects. | Complete |
| Feature complete   | Ticketmaster search, confirmation thresholds, event management, leaving groups, and maps are integrated.                   | Complete |
| Acceptance testing | Critical flows pass on mobile and desktop, including errors and empty states.                                              | in Progress |
| Portfolio beta     | A small invited group successfully uses a deployed build and provides feedback.                                            | Not started |
| Portfolio release  | Deployment, demo content, screenshots, [README](https://github.com/spawnixx/Weekender/blob/main/README.md), and project narrative are complete.                                         | In Progress |

### Launch Checklist

#### Product

* [x] Registration, login, logout, and session restoration work in production.
* [x] Users can create and join groups without developer assistance.
* [x] Event creation, voting, confirmation, and closure work end to end.
* [x] Owner and member permissions behave correctly.

#### Security and Privacy

* [x] Production cookies use secure settings.
* [x] CORS accepts only approved client origins.
* [x] Authorization tests cover unauthenticated, non-member, member, and owner requests.
* [x] Environment files and secrets are excluded from Git.
* [x] Ticketmaster and Google Maps keys use appropriate restrictions.
* [x] Sensitive values are excluded from logs and error responses.

#### Data and Integrations

* [ ] Production migrations can initialize the database safely.
* [x] Database constraints prevent duplicate memberships and votes.
* [x] Ticketmaster outages display a recoverable error.
* [x] Google Maps outages do not block the event page.
* [x] Seed or demo data is available for portfolio reviewers.

#### Experience and Quality

* [x] Critical flows are tested at mobile and desktop widths.
* [x] Loading, empty, success, and failure states are present.
* [x] The application has no known critical or high-severity defects.

#### Documentation and Deployment

* [ ] The [README](https://github.com/spawnixx/Weekender/blob/main/README.md) includes setup instructions and screenshots.
* [ ] Wiki pages match the current implementation.
* [ ] Production environment variables are configured.
* [ ] Client, server, and database deployments use HTTPS.
* [ ] A bug-report link is available to testers.

### Release Criteria

Weekender is ready for its portfolio release when:

* Every P0 requirement is complete.
* No critical authentication, authorization, or data-integrity defects remain.
* A new user can register, join a group, view an event, and vote without assistance.
* An owner can manage membership without exposing controls to unauthorized members.
* External API failures do not break saved group data or critical navigation.
* The deployed application works at supported mobile and desktop sizes.

### Risks and Mitigations

| Risk                         | Potential impact                                 | Mitigation                                                                                     |
| ---------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| Low member participation     | Proposals remain undecided.                      | Use clear deadlines, visible voter status, sensible thresholds, and future reminders.          |
| Ticketmaster or Maps outage  | Discovery or map functionality is unavailable.   | Preserve custom events, save normalized data, and show recoverable errors.                     |
| Authorization gap            | A user accesses or changes another group’s data. | Centralize authorization middleware and add negative integration tests.                        |
| Ambiguous confirmation rules | Members distrust event status.                   | Display the rule and document ties, no votes, abstentions, expiration, and membership changes. |
| Scope expansion              | The portfolio release is delayed.                | Protect P0 scope and defer calendar, real-time synchronization, payments, and native apps.     |

### Measurement Plan

* **Activation:** account created → group created or joined → first vote cast
* **Engagement:** proposals viewed, votes cast, vote changes, and active members per group
* **Outcome:** proposals confirmed, proposals closed, participation rate, and time to decision
* **Retention:** groups creating or voting on another event within 7 and 30 days
* **Quality:** API error rate, failed invite joins, third-party failures, and critical-flow completion rate

---

## Acceptance Scenarios

| Scenario                                   | Expected result                                                               |
| ------------------------------------------ | ----------------------------------------------------------------------------- |
| A user refreshes a protected route         | The profile loads from the secure cookie and the user remains on the page.    |
| A logged-out user opens an invite          | The invite is preserved through authentication and joining resumes afterward. |
| A non-owner attempts to remove a member    | The API returns `403` and membership remains unchanged.                       |
| A member votes more than once              | The existing vote is updated instead of creating a duplicate record.          |
| A voting deadline passes                   | The event closes and additional votes are rejected.                           |
| A Ticketmaster event is added twice        | The duplicate is rejected or handled idempotently.                            |
| The Google Maps key is missing or rejected | Event details still load and the map shows a recoverable error state.         |

---

## Revision History

| Date            | Change                        | Author             |
| --------------- | ----------------------------- | ------------------ |
| August 17, 2026 | Initial Weekender PRD created | Gabriel Thornburgh |



