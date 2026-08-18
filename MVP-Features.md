# Weekender MVP Features

[Home](Home) · [Product Requirements](https://github.com/spawnixx/Weekender/wiki/PRD:-Weekender) · [Tech Stack](Tech-Stack) · [User Flow](User-Flow)

## MVP Goal

The Weekender MVP will allow authenticated users to create or join groups, propose events, vote on those events, and view confirmed group plans from one shared dashboard.

The MVP is complete when a group can move through the entire planning process:

> Create a group → invite members → propose events → collect votes → confirm an event

---

## 1. Authentication and User Accounts

### Requirements

- [x] Users can create an account using an email address and password.
- [x] Email addresses must be unique.
- [x] Users can log in and log out securely.
- [x] Authentication persists when the page is refreshed.
- [x] Users have a simple profile.
- [x] Users can edit their profile name.
- [x] Users can change their password by providing their current password.
- [x] Unauthenticated users are redirected away from protected pages.

### Acceptance Criteria

- A new user can register and immediately access authenticated features.
- A returning user can log in with valid credentials.
- Invalid credentials return a clear error without revealing sensitive information.
- Refreshing a protected page does not log out an authenticated user.
- Logging out clears the session and prevents access to protected pages.

---

## 2. Group System

### Group Creation

- [x] An authenticated user can create a group.
- [x] The creator provides a group name.
- [x] The creator is assigned the **Owner** role automatically.
- [x] Each group has exactly one owner.

### Invitations and Joining

- [x] Each group receives a unique invite code.
- [x] Each group can be joined through an invite link.
- [x] A logged-out invite recipient can register or log in and then resume joining the group.
- [x] A user cannot join the same group more than once.

### Group Membership

- [x] Weekender stores the users who belong to each group.
- [x] Group content is visible only to group members.
- [x] The group dashboard displays all current members.
- [x] Member roles are visible in the member list.

### Acceptance Criteria

- Creating a group creates both the group and its owner membership.
- Joining with a valid invitation adds one membership record.
- Invalid invitations show a clear error.
- Non-members cannot access private group data.
- A group remains available after an event is completed unless it is deleted.

---

## 3. Roles and Permissions

### Owner

Each group has one owner. The owner has full control over the group and its settings.

#### Owner Permissions

- [x] Create the group.
- [x] Name the group.
- [x] Enter initial member email addresses.
- [x] Update group settings.
- [x] Propose events.
- [x] Cancel events.
- [x] Remove members.
- [x] Delete the group.

### Member

The Member role is assigned by default when a user joins a group.

#### Member Permissions

- [x] View group content.
- [x] View group members.
- [x] Propose events.
- [x] View proposed and confirmed events.
- [x] Vote on proposed events.
- [x] Change an existing vote while voting remains open.
- [x] Leave the group.

### Permission Rules

- [x] Permissions are enforced by the backend, not only hidden in the interface.
- [x] A member cannot change group settings.
- [x] A member cannot remove another member.
- [x] A member cannot delete the group.
- [x] The owner cannot accidentally remove themselves while the group still exists.

---

## 4. Event System

### Custom Events

- [x] Any group member can create a custom event.
- [x] Custom events appear in the same list as imported events.
- [x] Event forms are validated on both the client and server.

### Ticketmaster Events

- [x] Users can search for events through the Ticketmaster API.
- [x] Ticketmaster results are converted into the Weekender event format.
- [x] Any group member can add a Ticketmaster event to a group.
- [x] The same Ticketmaster event cannot be added to the same group twice.

### Event Information

Each event can include:

- [x] Title
- [x] Start date and time
- [x] Optional end date and time
- [x] Location
- [x] Image, when available
- [x] Description
- [x] Price or estimated cost
- [x] What to bring
- [x] Voting deadline
- [x] Event status

### Event Statuses

- `proposed`: Voting is open and the event has not reached its threshold.
- `confirmed`: The event reached the required vote threshold.
- `closed`: Voting ended without confirmation, or the event was cancelled.

### Acceptance Criteria

- Custom and Ticketmaster events use a consistent display format.
- An event cannot be created without its required information.
- An optional end date must occur after the start date.
- The voting deadline must occur before the event starts.
- Cancelled or expired events cannot accept new votes.

---

## 5. Voting

### Requirements

- [x] Group members can vote on proposed events.
- [x] Each user has one current vote per event.
- [x] Votes are stored in PostgreSQL.
- [x] A member can change their vote while voting is open.
- [x] The dashboard displays vote counts for each event.
- [x] Voting changes appear without requiring a manual page refresh.
- [x] An event becomes confirmed as soon as the threshold is reached.
- [x] Voting closes when the deadline expires.

### Voting Rules

- A vote belongs to both one user and one event.
- Submitting another vote updates the user's existing vote.
- Only current group members can vote.
- Votes cannot be submitted after the voting deadline.
- The system evaluates the confirmation threshold after every vote change.

### Acceptance Criteria

- Duplicate vote records cannot be created for the same user and event.
- Vote totals remain correct after a user changes their vote.
- The event status updates immediately when the threshold is reached.
- Users receive a clear error if voting is closed or they lack permission.

---

## 6. Profile Page

### Requirements

- [x] Display the user's profile information.
- [x] Allow the user to edit their profile name.
- [x] Allow the user to change their password.

### Acceptance Criteria

- Selecting a group opens the correct group dashboard.
- The user cannot see groups they do not belong to.
- Profile changes appear throughout the application after a successful update.

---

## 7. Groups View

The Groups View displays all groups the authenticated user belongs to and provides access to group creation and joining.

### Requirements

- [x] Display all groups the current user belongs to.
- [x] Display basic information for each group.
- [x] Allow the user to select a group to open its Group View.
- [x] Allow the user to create a new group.
- [x] Allow the user to join a group using an invite code.
- [x] Show an appropriate empty state when the user has no groups.

### Acceptance Criteria

- Only groups the authenticated user belongs to are displayed.
- Selecting a group opens the correct Group View.
- Newly created or joined groups appear in the list.
- Users can access the create-group and join-group flows from this page.

## 8. Group Viewer

The group viewer is each individual group's page.

### Dashboard Content

- [x] Group name
- [x] Group owner
- [x] Invite link or code
- [x] Group members and roles
- [x] Unified event list
- [x] Vote counts for each event
- [x] Confirmed events

### Event Organization

- [x] Proposed events are sorted by voting deadline from soonest to latest.
- [x] Confirmed events are visually separated from active proposals.
- [x] Closed or cancelled events are visually separated from active events.
- [x] Event cards clearly display status and voting information.

### Acceptance Criteria

- Members can determine which events need a vote without opening every event.
- Members can determine which events have been confirmed.
- Owners can access management actions from the dashboard.
- Members do not see controls they are not authorized to use.

---

## 9. MVP Completion Checklist

Weekender is ready for MVP release when:

- [x] A user can register, log in, update their profile, and log out.
- [x] A user can create a named group and become its owner.
- [x] Another user can join through a valid invite link or code.
- [x] The owner can configure a deadline and vote threshold.
- [x] The owner can create a custom event.
- [x] Members can view the event and cast one vote each.
- [x] Vote changes appear without a manual refresh.
- [x] The event becomes confirmed when the threshold is reached.
- [x] The dashboard clearly separates proposed, confirmed, and closed events.
- [x] Owners and members are restricted to their permitted actions.
- [x] Critical flows work on both mobile and desktop screens.
- [x] No critical authentication, authorization, or data-integrity defects remain.

---

## Related Documentation

- [Product Requirements Document](https://github.com/spawnixx/Weekender/wiki/PRD:-Weekender)
- [Tech Stack](Tech-Stack)
- [Mock Designs](Mock-Designs)
- [User Flow](User-Flow)
- [Data Structures](Data-Structures)
- [API Design](API-Design)
