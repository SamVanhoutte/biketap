# Feature Specification: Bar Drink Tracker

**Feature Branch**: `001-bar-drink-tracker`  
**Created**: 2026-02-19  
**Status**: Draft  
**Input**: User description: "A website should be created where users can log on with e-mail and password where they can find different bars in the proximity (ordered from closest to furthest away) and there, they can keep track of their drinks they ordered, so at the end of the session, they get an overview of the different drinks they had"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - User Registration & Login (Priority: P1)

A new user visits the website and creates an account using their e-mail address and a password. On subsequent visits, the user logs in with the same credentials. After logging in, the user is taken to the main screen where they can begin exploring nearby bars.

**Why this priority**: Without authentication, no other feature can function. Users need an account to persist their drink history and access personalised proximity-based bar listings.

**Independent Test**: Can be fully tested by registering a new account and then logging in with those credentials. Delivers the foundational gate for all other features.

**Acceptance Scenarios**:

1. **Given** an unregistered user, **When** they provide a valid e-mail and a password (minimum 8 characters), **Then** an account is created and they are logged in automatically.
2. **Given** a registered user, **When** they enter their correct e-mail and password on the login screen, **Then** they are authenticated and redirected to the main bar discovery screen.
3. **Given** a registered user, **When** they enter an incorrect password, **Then** they see a generic error message ("Invalid e-mail or password") and are not logged in.
4. **Given** any user, **When** they attempt to register with an e-mail that is already in use, **Then** they see an error indicating the e-mail is already registered.
5. **Given** a logged-in user, **When** they choose to log out, **Then** their session ends and they are returned to the login screen.

---

### User Story 2 - Discover Nearby Bars (Priority: P2)

A logged-in user sees a list of bars in their proximity, ordered from the closest to the furthest away. The system uses the user's current location to calculate distances. The user can browse the list and select a bar to start tracking drinks there.

**Why this priority**: Bar discovery is the core value proposition — users need to find a bar before they can track drinks. This story delivers the primary navigation experience.

**Independent Test**: Can be fully tested by logging in, granting location access, and verifying that a list of bars appears sorted by distance. Delivers value even without drink tracking (bar discovery alone is useful).

**Acceptance Scenarios**:

1. **Given** a logged-in user who grants location permission, **When** the bar list loads, **Then** bars are displayed in ascending order of distance from the user's current location.
2. **Given** a logged-in user who grants location permission, **When** bars are displayed, **Then** each bar entry shows the bar name, address, and distance from the user (e.g., "350 m" or "1.2 km").
3. **Given** a logged-in user, **When** they deny location permission, **Then** they see a clear message explaining that location access is required to find nearby bars, with instructions on how to enable it.
4. **Given** a logged-in user viewing the bar list, **When** they manually trigger a refresh (e.g., pull-to-refresh or tap a refresh button), **Then** the list updates to reflect their current location with new distances and ordering.

---

### User Story 3 - Track Drinks at a Bar (Priority: P3)

A logged-in user selects a bar from the nearby list, which immediately begins a drinking session at that bar. During the session, they add each drink they order (name and optionally a category/type). Drinks are recorded in real time and associated with the selected bar and the current session.

**Why this priority**: Drink tracking is the core interactive feature that drives repeat usage. Once a user can find a bar, recording drinks is the natural next action.

**Independent Test**: Can be fully tested by selecting a bar, adding multiple drinks, and verifying they appear in the session's drink list. Delivers the primary tracking value.

**Acceptance Scenarios**:

1. **Given** a logged-in user who has selected a bar, **When** they add a drink by entering its name (and optionally a category such as "Beer", "Cocktail", or "Wine"), **Then** the drink appears in their current session list with a timestamp.
2. **Given** a user in an active session, **When** they add multiple drinks, **Then** all drinks are listed in chronological order within the session.
3. **Given** a user in an active session, **When** they accidentally add a wrong drink, **Then** they can remove it from the session list.
4. **Given** a user in an active session, **When** they close the browser or lose connection temporarily, **Then** all previously recorded drinks in the session are preserved.

---

### User Story 4 - End-of-Session Drink Overview (Priority: P4)

When the user decides to end their session at a bar, they receive a summary overview of all drinks consumed during that session. The overview shows the bar name, session date/time, a list of all drinks ordered, and totals (e.g., total number of drinks).

**Why this priority**: The session overview is the payoff moment — it gives users the value of having tracked their drinks. It is dependent on Stories 2 and 3 being in place.

**Independent Test**: Can be fully tested by completing a session with several drinks and then ending the session to view the summary. Delivers the recap/reflection value.

**Acceptance Scenarios**:

1. **Given** a user with an active session containing at least one drink, **When** they end the session, **Then** they see a summary showing: bar name, session date, list of all drinks with timestamps, and total drink count.
2. **Given** a user viewing the session overview, **When** the summary is displayed, **Then** drinks are listed in the order they were added.
3. **Given** a user who has ended a session, **When** they return to the app later, **Then** they can access past session summaries from their history.

---

### User Story 5 - Session History (Priority: P5)

A logged-in user can view a history of all their past drinking sessions. Each entry shows the bar name, date, and total number of drinks. Tapping a past session shows the full drink list for that session.

**Why this priority**: History provides long-term value and a reason for users to return. It depends on all prior stories.

**Independent Test**: Can be fully tested by completing multiple sessions at different bars and then browsing the history list. Delivers retrospective insight.

**Acceptance Scenarios**:

1. **Given** a logged-in user with past sessions, **When** they navigate to their session history, **Then** they see a list of all past sessions ordered by most recent first, showing bar name, date, and drink count.
2. **Given** a user viewing session history, **When** they select a past session, **Then** the full drink list for that session is displayed.
3. **Given** a new user with no past sessions, **When** they navigate to session history, **Then** they see a friendly empty state message encouraging them to start their first session.

---

### Edge Cases

- What happens when the user's location cannot be determined (GPS unavailable, browser doesn't support geolocation)?
- What happens when there are no bars within a reasonable radius (e.g., 50 km) of the user?
- What happens when a user has an active session at one bar and tries to start a session at another bar? (Assumption: only one active session at a time; the user must end the current session first.)
- What happens if the user's session is idle for an extended period (e.g., 8+ hours)? (Resolution: active sessions are automatically ended at midnight local time, generating a summary as if the user ended the session manually.)
- How does the system handle duplicate drink names within a session (e.g., ordering the same beer twice)? (Assumption: each drink entry is independent; duplicates are allowed and displayed separately.)
- What happens when a user tries to register with an invalid e-mail format?
- What happens if the bar data source is temporarily unavailable?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST allow users to register an account using an e-mail address and password.
- **FR-002**: System MUST validate e-mail format during registration and reject invalid e-mail addresses.
- **FR-003**: System MUST enforce a minimum password length of 8 characters.
- **FR-004**: System MUST securely store passwords (never in plain text).
- **FR-005**: System MUST allow registered users to log in with their e-mail and password.
- **FR-006**: System MUST display a generic error message on failed login attempts to prevent user enumeration.
- **FR-007**: System MUST allow logged-in users to log out, ending their session.
- **FR-008**: System MUST request the user's current geographical location (with their permission) to determine proximity to bars.
- **FR-009**: System MUST display a list of bars sorted by distance from the user's current location, from closest to furthest.
- **FR-010**: Each bar listing MUST display at minimum: bar name, address, and distance from the user.
- **FR-011**: System MUST display a clear message when location access is denied, explaining why it is needed.
- **FR-012**: System MUST start a drinking session automatically when a user selects a bar (single-step action).
- **FR-013**: System MUST allow only one active session per user at any given time.
- **FR-014**: System MUST allow users to add drinks to an active session by providing a drink name and optionally a category/type.
- **FR-015**: Each recorded drink MUST be associated with a timestamp indicating when it was added.
- **FR-016**: System MUST allow users to remove a drink from the active session.
- **FR-017**: System MUST persist all drinks in a session so they survive browser refreshes or temporary disconnections. Adding new drinks requires an active network connection; offline drink entry is not supported.
- **FR-018**: System MUST allow users to end an active session.
- **FR-019**: Upon ending a session, the system MUST display a summary showing: bar name, session date/time, ordered list of drinks with timestamps, and total drink count.
- **FR-020**: System MUST store completed sessions so users can review them later.
- **FR-021**: System MUST provide a session history view listing all past sessions in reverse chronological order.
- **FR-022**: Users MUST be able to select a past session from history to view its full drink list.
- **FR-023**: System MUST display friendly empty-state messages when no bars are found or no session history exists.
- **FR-024**: System MUST allow users to optionally set a display name in their profile.
- **FR-025**: System MUST automatically end any active session at midnight (local time), generating the session summary as if the user had ended it manually.
- **FR-026**: System MUST display all bars within the search radius without pagination; the user scrolls through the full list.
- **FR-027**: System MUST provide a manual refresh mechanism (e.g., refresh button) for the bar list to update distances based on the user's current location.

### Key Entities

- **User**: A registered person with an e-mail address and password who uses the system. Key attributes: e-mail, display name (optional), account creation date.
- **Bar**: A drinking establishment with a known location. Key attributes: name, address, geographical coordinates (latitude/longitude).
- **Session**: A time-bounded visit to a specific bar by a specific user. Key attributes: associated bar, associated user, start time, end time (null if active), status (active/completed).
- **Drink**: An individual drink ordered by a user during a session. Key attributes: drink name, category/type (optional), timestamp of when it was added, associated session.

## Assumptions

- The source of bar data (names, addresses, coordinates) is an external data set or service; the specifics of this data source will be determined during planning.
- Distance is calculated as straight-line (as the crow flies); routing/walking distance is not required.
- The default search radius for nearby bars is 10 km; this may be configurable in a future iteration.
- E-mail verification (confirming the user owns the e-mail) is not required for the initial version but may be added later.
- Password reset functionality is not in scope for this feature but is a logical follow-up.
- Drink entries are free-text names; there is no predefined drink catalogue (users type whatever they ordered).
- The system does not track drink prices or volumes — only names and timestamps.
- Session history is retained indefinitely; no automatic purging.
- Only one active session per user at a time; starting a new session requires ending the current one.
- Single-device usage is assumed; concurrent multi-device access to the same session is not handled.
- The bar list displays all results within the search radius without pagination.
- The bar list refreshes only on manual user action (not automatically).
- Adding new drinks requires an active network connection.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can complete account registration in under 2 minutes.
- **SC-002**: Users can log in and see the nearby bars list within 5 seconds of submitting credentials.
- **SC-003**: The bar list displays bars in correct distance order 100% of the time when location is available.
- **SC-004**: Users can add a drink to a session in under 10 seconds (from intent to confirmed entry).
- **SC-005**: 95% of users can complete the full flow (login → find bar → track drinks → view summary) on their first attempt without external help.
- **SC-006**: Session data persists across browser refreshes with zero data loss.
- **SC-007**: The end-of-session overview accurately reflects all drinks added during the session, with correct timestamps and totals.
- **SC-008**: Users can retrieve any past session from history within 3 interactions (navigate to history → select session → view details).
