# User Flow

[Home](Home) · [Product Requirements](Product-Requirements-Document) · [Mock Designs](Mock-Designs) · [API Design](API-Design)

## Flow Diagram

```mermaid
flowchart TD
    A([Visit Weekender]) --> B{Authenticated?}

    B -- No --> C[Register or Log In]
    B -- Yes --> D[Groups View]
    C --> D

    %% Profile is optional, not part of the required main path
    D --> P[Profile]
    P --> P1[Edit Username / Password]
    P --> D

    %% Group selection
    D --> E{Choose Group Action}

    E -- Create --> F[Create Group]
    E -- Join --> G[Join Group<br/>Invite Code or Link]
    E -- Open --> H[Open Existing Group]

    F --> F1[Create Group Record<br/>Generate Invite Code<br/>Assign Creator as Owner]
    F1 --> H

    G --> G1{Valid Invite?}
    G1 -- No --> G2[Show Invite Error]
    G1 -- Yes --> H

    %% Main group view
    H --> I[Group View<br/><br/>Event Proposals<br/>Voting<br/>Members<br/>Confirmed Events]

    %% Owner/member management
    I --> J{Owner?}
    J -- Yes --> J1[Manage Members / Group Settings]
    J -- No --> I
    J1 --> I

    %% Event browsing and creation
    I --> K{Event Action}

    K -- Create Custom Event --> L[Custom Event Form<br/><br/>Title<br/>Date<br/>Location<br/>Description<br/>Voting Deadline]

    K -- Find Events --> M[Ticketmaster Event Search]
    M --> M1[Select Event Result]

    L --> N[Client Validation]
    M1 --> N

    N --> O[Server Validation]
    O --> O1{Valid and Authorized?}

    O1 -- No --> O2[Show Actionable Error]
    O1 -- Yes --> Q[Save Event as Proposed]

    Q --> I

    %% Event details
    I --> R[Open Event]
    R --> R1[Event Details<br/><br/>Deadline<br/>Vote Totals<br/>Current Vote]
    R1 --> S{Vote?}

    %% Voting
    S -- Yes --> T[Cast or Change Vote]
    S -- No --> I

    T --> U[Verify Membership<br/>and Voting Period]
    U --> V{Vote Allowed?}

    V -- No --> V1[Show Voting Error]
    V -- Yes --> W[Insert or Update Vote]

    W --> X[Refresh Totals<br/>and Member Vote State]
    X --> Y{Threshold Met<br/>or Voting Expired?}

    Y -- Threshold Met --> Z[Mark Event Confirmed]
    Y -- Voting Expired --> AA[Mark Event Closed]
    Y -- Neither --> I

    Z --> I
    AA --> I

```

## Invite Flow

1. A group owner shares an invite code or link.
2. The recipient opens the invitation.
3. Weekender validates that the group exists.
4. If the recipient is logged out, Weekender stores the pending invite and sends them to authentication.
5. After registration or login, Weekender resumes the invitation.
6. The API prevents duplicate membership.
7. The new member lands on the group page.

## Event Proposal Flow

1. An authorized user chooses **Create event** or **Find events**.
2. For a custom event, the user enters details and a voting deadline.
3. For Ticketmaster, the user searches and selects a normalized result.
4. The client validates the form.
5. The server validates authorization and data.
6. The event is saved as `proposed` and appears in the group.

## Voting Flow

1. A member opens a proposed event.
2. Weekender displays the deadline, totals, and current vote.
3. The member selects yes or no.
4. The server verifies membership and the voting period.
5. The vote is inserted or updated.
6. Totals and member state refresh.
7. Weekender evaluates whether the event should be confirmed or closed.

## Owner Management Flow

1. The owner opens the member manager.
2. Weekender shows the group roster and roles.
3. The owner chooses a permitted management action.
4. The API verifies ownership before changing data.
5. The interface refreshes the roster or shows an actionable error.

## Important Error Paths

- Invalid or expired invitation
- User already belongs to the group
- Unauthenticated access to a protected page
- Non-member access to a group
- Member attempting an owner-only action
- Invalid event dates or voting deadline
- Vote submitted after voting closes
- Ticketmaster or Google Maps unavailable

