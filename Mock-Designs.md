# Mock Designs

[Home](Home) · [Product Requirements](https://github.com/spawnixx/Weekender/wiki/PRD:-Weekender) · [MVP Features](MVP-Features) · [User Flow](User-Flow)


## Design Direction

Weekender should feel friendly, clear, and decision-focused. Event status, voting actions, and group membership should be understandable without instructions.

### Visual Tokens

| Role | Value |
| --- | --- |
| Canvas | `#FAFAF9` |
| Panel | `#FFFFFF` |
| Primary text | `#17171A` |
| Secondary text | `#6B6B66` |
| Border | `#E4E4E1` |
| Poppy accent | `#E8492C` |
| Teal accent | `#0F6E5C` |
| Gold accent | `#966412` |
| Muted surface | `#F1F0EC` |
| Display type | Fraunces |
| Interface type | Inter |
| Code / metadata type | JetBrains Mono |

## Authentication
<img width="899" height="735" alt="image" src="https://github.com/user-attachments/assets/b00025a8-1b37-49f7-9a06-ede0f27c1db9" />



**Purpose:** Give new and returning users a single, focused entry point using login and registration tabs.

**Requirements:**

- Display validation errors beside the relevant field.
- Preserve a pending group invitation through authentication.
- Redirect an authenticated user to the intended protected page.
<img width="960" height="720" alt="Authentication" src="https://github.com/user-attachments/assets/ccd37309-98d4-4760-8539-12fbd7c8bbef" />

<img width="960" height="720" alt="Authentication" src="https://github.com/user-attachments/assets/b5b32e9a-4f51-4269-9d18-1e03019a97b0" />


## Groups Dashboard

<img width="718" height="566" alt="image" src="https://github.com/user-attachments/assets/b984e030-1caf-46fe-b744-6a9a50e51004" />




**Purpose:** Show the user's groups and make creating or joining a group easy.

**Requirements:**

- Each group card clearly identifies the group.
- Create and join actions remain visible without competing with the group list.
- Empty and loading states explain what the user can do next.
<img width="960" height="720" alt="Groups Dashboard" src="https://github.com/user-attachments/assets/761abdf4-e093-4fda-8a55-92a98005b71a" />

## Group Detail

<img width="742" height="655" alt="image" src="https://github.com/user-attachments/assets/256726fc-1bc7-49f0-92ad-bdee882e9157" />



**Purpose:** Act as the shared planning workspace for members, event proposals, and decisions.

**Requirements:**

- Separate proposed, confirmed, and closed events.
- Show invite information without overpowering event content.
- Restrict management actions according to role.
<img width="960" height="720" alt="image" src="https://github.com/user-attachments/assets/ec731149-d40b-477e-b7fa-659a9768aa2a" />

## Event Card and Voting

<img width="1610" height="481" alt="image" src="https://github.com/user-attachments/assets/5e8b8bb8-4838-4273-b993-61890a21f17f" />



**Purpose:** Present enough information to make a decision and vote quickly.

**Requirements:**

- Display status, date, time, location, image, and voting deadline.
- Show yes/no actions and the current member's selection.
- Do not communicate a vote or status through color alone.
- Keep secondary actions in a compact menu.
<img width="720" height="480" alt="image" src="https://github.com/user-attachments/assets/9537dd00-3aac-4082-8062-9c76bab4e4d9" />

## Event Discovery

<img width="844" height="519" alt="image" src="https://github.com/user-attachments/assets/44d10abb-292f-4577-b424-b35e8b30e493" />



**Purpose:** Let users find local events without cluttering the main group page.

**Requirements:**

- Search by city and keyword.
- Display paginated results with image, date, time, and location.
- Clearly distinguish events already added to the group.
<img width="720" height="480" alt="image" src="https://github.com/user-attachments/assets/3ecbf3fe-071b-4c46-bee0-ba3f22edcabf" />

<img width="720" height="480" alt="image" src="https://github.com/user-attachments/assets/f661977a-18ca-488e-82ed-c737a4a27c58" />

