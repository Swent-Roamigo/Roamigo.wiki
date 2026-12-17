# Roamigo: Handbook & Decision Log

After each team meeting, important decisions regarding development, architecture,
workflow, communication, conventions, risks, and project organization should be
recorded here.

**New here?** Start with [Onboarding](Onboarding). Then read [Architecture](Architecture), [Testing and CI](Testing-and-CI) and the [Agentic pipeline](Agentic-Pipeline). The code-level docs are in the [repository's `docs/` folder](https://github.com/Swent-Roamigo/Roamigo/tree/main/docs).

The goal is to make team decisions easy to find and avoid ambiguity during development.

---

## 1. Development Workflow

Development is organized around Git branches and Pull Requests (PRs).

Each Sprint task should normally be developed on its own branch. Changes are merged
into the main branch through a Pull Request.

Work should be pushed regularly rather than only at the end of a Sprint. When early
feedback would be useful, a Draft PR should be opened.

PRs should be submitted early enough for teammates to review them before the Sprint Review.

---

## 2. Pull Requests & Code Reviews

Every Pull Request must be reviewed and approved by at least one teammate before
being merged.

The reviewer should review both the design and implementation and look for:

- Bugs
- Integration problems
- Maintainability issues
- Architecture/design problems
- Opportunities for improvement

For new features, particular attention should be given to architecture and integration
with existing components.

A good Pull Request should follow [this guide](https://github.com/Swent-Roamigo/Roamigo/wiki/Creating-branches-and-writing-pull-requests).

### Review Comments

Review comments are written in English and should address the code rather than the author.

The following prefixes can be used:

- **Important:** should be addressed before merging
- **Question:** requires clarification or discussion
- **Nitpick:** minor suggestion that does not necessarily block the PR

The Scrum Master is responsible for ensuring that reviews are completed in a timely
manner so that teammates are not blocked.

---

## 3. Communication Protocol

We use different communication channels depending on the type of discussion.

### Telegram

Telegram is the primary channel for:

- Quick questions
- Short discussions
- Status updates
- Notifying teammates about PRs requiring review
- Time-sensitive communication

### Discord

Our private Discord server is used for longer technical discussions.

Dedicated channels should be used when a discussion or decision may need to be
found again later.

## 4. Architecture Decisions

Roamigo follows an architecture based on MVVM.

### Architecture diagrams

#### M2 (12 Nov 2026)
Synced with `main` @ `cf0758b`, plus PRs #248, #287 and #290 (marked `[PR #n]` in the diagram; #287 has since been merged). The diagram shows the target architecture: the table below lists which parts are built on `main` and which are still planned. Open the image in a new tab to read it.

[Open the M2 diagram (12 Nov 2026)](https://github.com/user-attachments/assets/7e01eb3e-742d-46ca-8db1-b3d2a99c86d9)

| Status | Parts of the diagram |
|---|---|
| **Built on `main`** | Sign-in, Profile, Permissions, Trips home, trip creation (Destination, Dates & travelers, Trip ready), Trip details, Trip members, Trip history, Explored world, Trip overview map, Trip map tab with live member locations, Votes (list, vote, create, close, results, tie resolution and revotes from #287), Photos (capture, offline queue, upload). Repositories: Auth, Trip, User, Friend, Destination, VisitedCountry, Vote, Photo, Location, Connectivity. |
| **Data layer only (no screen yet)** | `ActivityRepository` (activities and suggestions), `PlaceRepository` (Mapbox place search). |
| **Planned** | Itinerary tab and `ItineraryViewModel`, Suggested places screen and `PlaceViewModel`, `FriendsViewModel` (the Friends screen is not connected to data yet), trip invitations and joining in `TripRepository`. |
| **In an open PR** | Verified-email user search (#248), live activity markers on the trip map (#290). |

#### Sprint 6 (19 Nov 2026)
Synced with `main` @ `7ca33fe`, plus PRs #316, #326, #331, #332 and #356 (marked `[PR #n]` in the diagram). PRs #337, #339 and #329 aren't drawn: the first two only change the design system and shared components, and #329 is a draft Friends redesign that the screen now on `main` replaces. The diagram shows the target architecture. Parts marked `[planned]` aren't built yet, and the table below lists what is on `main`. Open the image in a new tab to read it.

[Open the Sprint 6 diagram (19 Nov 2026)](https://github.com/user-attachments/assets/c39e365b-4cb3-46e6-9ac1-9e010c5bb892)

| Status | Parts of the diagram |
|---|---|
| **Built on `main`** | Sign-in, Profile, Permissions, Trips home, trip creation (Destination, Dates & travelers, Trip ready), Trip details, Trip members, Trip history, Explored world, Trip overview map, Trip map tab with live member locations and live activity markers (#290), Votes (list, vote, create, close, results, tie resolution and revotes from #287), Photos (capture with the photo's location, offline queue, upload), Friends screen (friends and requests, accept, decline, remove), Invite sheet (share or stop sharing an invitation link). Repositories: Auth, Trip, User (with verified-email search from #248), Friend, Destination, VisitedCountry, Activity, Place, Vote, Photo, Location, Connectivity, plus `TripInvitationService`. Cloud Functions: vote, invitation and email-lookup callables, and the location triggers. |
| **Built, not reachable from the app yet** | Activity form and `ActivityFormViewModel`, Place picker and `PlacePickerViewModel`, `FriendsSearchViewModel` (no screen yet). The invitation preview and accept functions are deployed, but the app doesn't call them yet. |
| **Planned** | Itinerary tab and `ItineraryViewModel`, suggestions (the Add sheet's Suggestion action; activities are created as `ACCEPTED` only), editing and deleting activities, sharing a trip from Trip ready. |
| **In an open PR** | Joining a trip from a link or a code (#316), the activity form's route with the place picker and its entry in the Add sheet (#326, #331), photo markers on the trip map (#332), Friends search screen (#356). |

**Changes since M2:** #248, #287 and #290 are merged. Trip invitations go through `TripInvitationService` and Cloud Functions instead of `TripRepository`, and are stored in a top-level `tripInvitations` collection that only the server can read or write. `FriendsViewModel` is connected, and search moved to `FriendsSearchViewModel`. The Suggested places screen became the Place picker, used by the new activity form. Photos get their position through `PhotoLocator` in `PhotosViewModel` instead of `PhotoRepository`.

#### Sprint 7 (26 Nov 2026)
Synced with `main` @ `9e69a85`, plus PRs #378, #434, #435, #440, #448 and #470 (marked `[PR #n]` in the diagram). PRs #329, #372, #374, #427 and #429 aren't drawn because they only change the UI, and neither are #337 and #339, which only change the design system and shared components. The diagram shows the target architecture. Parts marked `[not wired yet]` are on `main` but no screen uses them yet; the table below lists what is built. Open the image in a new tab to read it.

[Open the Sprint 7 diagram (26 Nov 2026)](https://github.com/user-attachments/assets/3bd796c1-2bfc-4f4c-999d-e143bf64c304)

| Status | Parts of the diagram |
|---|---|
| **Built on `main`** | Sign-in, Profile, Permissions, Trips home (with joining a trip by code), trip creation (Destination, Dates & travelers, Trip ready), Trip details with the weather forecast card, Trip members (with an Invite button), Trip history, Explored world, Trip overview map, Trip map tab with live member locations, live activity markers and photo markers (#332), Votes (list, vote, create, close, results, tie resolution and revotes, with a dismissible hint), Photos (capture with the photo's location, offline queue, upload), Friends screen (friends and requests: accept, decline, cancel, remove), Friends search (#356), Invite sheet, Join trip from a `roamigo://invite` link or a code (#316), Activity form opened from the Add sheet, with the Place picker (#326, #331). Location sharing resumes when the app restarts. Repositories: Auth, Trip, User, Friend, Destination, VisitedCountry, Activity, Place, Vote, Photo, Location, Connectivity and Weather (Open-Meteo, cached on the phone), plus `TripInvitationService`. Cloud Functions: vote, invitation and email-lookup callables, and the location triggers. |
| **Built, not reachable from the app yet** | `NotificationRepository` and `NotificationsViewModel` (no inbox screen yet); the notification triggers already write an entry for each new friend request and each new trip vote. `ItineraryViewModel` (no Plan screen yet). `SuggestionVoteRepository`, which writes a suggestion and its YES/NO vote together. The direct trip invitation callables (send, list incoming, list sent), which the app doesn't call yet. |
| **Planned** | The Add sheet's Suggestion action (activities are created as `ACCEPTED` only), editing activities from the app, sending a trip invitation directly to a friend from the app. |
| **In an open PR** | Notification inbox screen (#378), its entry from Profile with an unread count and a badge for new friend requests on the Friends tab (#434), opening a new-vote notification on the trip's Votes tab (#435), the day-by-day Plan replacing the Detail tab's content (#440), the weather chip on the Trips home main trip card (#448), directions from the trip map to a maps app (#470). |

**Changes since Sprint 6:** #316, #326, #331, #332 and #356 are merged. The trip has four tabs (Detail, Map, Votes, Photos); the Itinerary tab is no longer drawn, and its day-by-day plan comes in #440 as the content of the first tab. New on `main`:
- the weather forecast: `TripForecastViewModel` and `WeatherRepository` → `CachingWeatherRepository` wrapping `OpenMeteoWeatherRepository`, cached in DataStore
- the data layer of in-app notifications: `NotificationRepository`, the `users/{uid}/notifications` collection and two Cloud Functions triggers
- suggestions created together with their vote (`SuggestionVoteRepository`)
- direct trip invitations on the server, stored in a `directTripInvitations` collection that only Cloud Functions can read or write
- `LocationSharingRestoreViewModel`, which resumes location sharing at launch

The `[planned]` tag is replaced by `[not wired yet]`, for code on `main` that no screen uses yet.

#### Sprint 8 (3 Dec 2026)
Synced with `main` @ `c21391d`, plus PRs #490, #538, #539, #542, #543, #556 and #557 (marked `[PR #n]` in the diagram). PRs #520 and #522 aren't drawn because they only change the UI, and neither is #553, which only changes a CI script. The diagram shows the target architecture. Parts marked `[not wired yet]` are on `main` but no screen uses them yet; the table below lists what is built. Open the image in a new tab to read it.

[Open the Sprint 8 diagram (3 Dec 2026)](https://github.com/user-attachments/assets/8a9ec513-570c-4fc3-a613-b97fd2b55b0b)

| Status | Parts of the diagram |
|---|---|
| **Built on `main`** | Sign-in, Profile (Notifications entry with an unread badge; signing out stops location sharing first), Permissions, Trips home (joining a trip by code, weather chip on the main trip card), trip creation (Destination, Dates & travelers, Trip ready), the trip screen with tabs Plan, Map, Votes and Photos, Plan tab (activities by day with a photo of each place, suggestions waiting for votes, weather forecast card, editing an activity, removing it with Undo), Trip members, Trip history, Explored world, Trip overview map, Trip map tab (live member locations, activity and photo markers, directions in an external maps app, a location chip that turns sharing on or off, a message when device location is off), Votes (list, vote, create, close, results, tie resolution and revotes, with a dismissible hint), Photos (capture with the photo's location, offline queue, upload), Friends screen (friends and requests: accept, decline, cancel, remove; a dot on the Friends tab while requests are pending), Friends search, Notifications inbox (a new-vote entry opens the trip on its Votes tab), Invite sheet (Link tab: share or stop a `roamigo://invite` link; Friends tab: invite a friend directly or revoke the invitation), Join trip from a link or a code, Activity form for new and existing activities (with duration chips and the Place picker, which searches around the trip's destination). Repositories: Auth, Trip, User, Friend, Notification, Destination, VisitedCountry, Activity, Place, PlacePhoto (Wikipedia), Vote, Photo, Location, Connectivity and Weather, plus `TripInvitationService`. Cloud Functions: vote, invitation (links and direct invitations) and email-lookup callables, the location triggers and the new-vote notification trigger. |
| **Built, not reachable from the app yet** | Suggestion form and `SuggestionFormViewModel`, which write a suggestion and its YES/NO vote together (the Add sheet's Suggestion action isn't connected yet). Receiving a direct trip invitation: `TripInvitationService` can list incoming invitations and accept or decline them, and the callables are deployed, but no screen uses them yet. |
| **Planned** | A screen for the direct trip invitations a user receives. |
| **In an open PR** | Direct trip invitations in the Notifications inbox (#490), photos next to the place search results (#538), popular places of the trip's city in the Place picker through a new `PopularPlaceRepository` (#539), the Suggestion form opened from the Add sheet, which is also available from the Votes tab (#542), one organizer-only rule (`Trip.isOrganizer`) for every invite entry point (#543), creation times set by the Firestore server and place names capped at 256 characters (#556), the trip creation draft kept across process death (#557). |

**Changes since Sprint 7:** #378, #434, #435, #440, #448 and #470 are merged, as well as #482, #483, #485, #489, #492, #495, #518, #519, #523, #526, #528, #529, #530, #534 and #540. Main changes:
- The day-by-day Plan replaces the Detail tab's content (#440): `TripDetailsViewModel` is gone and `ItineraryViewModel` is connected. The forecast card moved to the Plan tab. The diagram row of the old Detail tab now shows the trip screen itself (its tabs and the Add sheet).
- Activities can be edited and removed (#482, #483, #485): `ActivityRepository` gains `updateActivity`, `deleteActivity` and `getAcceptedActivity`, and `firestore.rules` lets members edit or remove `ACCEPTED` activities. `EditActivityViewModel` loads the activity for the form. `ActivityRemovalViewModel`, owned by `RoamigoApp`, keeps an Undo window before the removal is stored.
- A photo of each activity's place on the Plan (#495): `PlacePhotoRepository` → `WikipediaPlacePhotoRepository`, app-wide in `RoamigoApplication`, which uses a new Wikipedia service.
- The suggestion form and its atomic submission (#523, #526, #528) are on `main`, marked `[not wired yet]` until #542.
- In-app notifications (#378, #434, #435): the inbox is reachable from Profile and a new-vote entry opens the trip's Votes tab. Friend-request entries were retired: `notifyTripVoteCreated` is now the only notification trigger, and the Friends tab dot comes from `PendingFriendRequestsViewModel`, which reads `FriendRepository`.
- Direct trip invitations (#489, #492, #530): the Invite sheet gains a Friends tab (`InviteFriendsViewModel`), `TripInvitationService` gains the direct-invitation calls, and the callables can accept, decline and revoke. The Invite sheet now opens from Trips home, Trip ready and Members.
- Location sharing (#518, #519, #529): the map's location chip turns sharing on or off, sharing is refused with a clear message while device location is off, and `ProfileViewModel` stops sharing before signing out (it now also depends on `LocationRepository` and `NotificationRepository`).
- Directions (#470) open an external maps app through an Intent from the View, shown as a new device box, not through a repository.
- The Place picker searches around the trip's destination (#540).

#### Sprint 9 (10 Dec 2026)
Synced with `main` @ `3cf3ebc`. All the PRs drawn as open in Sprint 8 are now on `main`, so the diagram has no `[PR #n]` or `[not wired yet]` marks left. This sync covers `main` only, without open PRs. PRs #520, #522, #563, #564, #565, #573, #580, #581, #582, #583, #584, #585 and #587 change only the UI, so they only update a few screen descriptions. PRs #571, #572, #590, #607, #635, #638 and #641 aren't drawn because they only change tests, documentation and CI. The diagram shows the target architecture, and the table below lists what is built. Open the image in a new tab to read it.

[Open the Sprint 9 diagram (10 Dec 2026)](https://github.com/user-attachments/assets/1ebec207-4fff-4c63-8092-0982e78e356c)

| Status | Parts of the diagram |
|---|---|
| **Built on `main`** | Sign-in, Profile (display name, photo and location sharing cards; Notifications with an unread badge; Trip invitations; Log out with a confirmation), Permissions, Trips home (today's date and a countdown, weather chip on the main trip card, joining a trip by code), trip creation (Destination, Dates & travelers, Trip ready; the draft survives process death), the trip screen with tabs Plan, Map, Votes and Photos (a header with the members, a Synced / Offline chip and the time of the last confirmed refresh, a banner once the trip has ended, and an Add sheet for an activity, a suggestion or a vote), Plan tab (activities by day with a photo of each place, suggestions waiting for votes, weather forecast card, editing an activity, removing it with Undo), Trip members (the organizer invites and removes members; the owner deletes the trip), Trip history (grouped by year, with the countries explored), Explored world, Trip overview map (one pin per trip, labelled with when it is), Trip map tab (live member locations, activity and suggestion pins with their details, photo markers, directions in an external maps app, the location chip that turns sharing on or off, a message when device location is off), Votes (list, vote, create, close, results, tie resolution and revotes, suggestions to vote on, a hint that can be reopened), Photos (capture with the photo's location, offline queue, upload), Friends screen, Friends search, Notifications inbox (a new-vote entry opens the trip's Votes tab; an invitation entry opens Trip invitations), Trip invitations (accept or decline a friend's invitation, retry a response that may not have arrived), Invite sheet (Link and Friends tabs), Join trip from a link or a code, Activity form for new and existing activities (works offline), Suggestion form opened from the Add sheet, Place picker (searches around the trip's destination, photos next to the results, the city's popular places). Repositories: Auth, Trip, User, Friend, Notification, Destination, VisitedCountry, Activity (an offline layer over Firestore), SuggestionVote, Place, PlacePhoto, PopularPlace, Vote, Photo, Location, Connectivity and Weather, plus `TripInvitationService` and `TripDeletionService`. Cloud Functions: vote callables; invitation callables (links, direct invitations, removing a member); trip deletion and email-lookup callables; the location triggers; and the new-vote notification trigger. |
| **Built, not reachable from the app yet** | Nothing: every part of the diagram is used by a screen. |
| **Planned** | A count of changes still waiting to be sent and a *Syncing* state in the trip header (#275). The Synced chip now only says that the device is online. |

**Changes since Sprint 8:** the changes of #490, #538, #539, #542, #543, #556 and #557 are on `main`, as well as those of #566, #576, #577, #578, #579, #601, #604, #605, #619 and #636. Main changes:
- Offline activity writes: `OfflineActivityRepository` now wraps `ActivityRepositoryFirestore`. Creations, edits and removals made offline wait in a DataStore queue (`activity_creations`, new device box). `ActivityCreationWorker` (WorkManager, one per account) then sends them in order. An edit sends only the fields that changed. A removal keeps its Undo deadline across restarts. New `trips/{tripId}/activityChanges` markers make sure a replayed edit is applied only once, and a TTL policy deletes them after 30 days.
- Reads say where their data comes from: the `read*` calls of `TripRepository` return a `TripReadResult` (server confirmed, cached, unavailable offline, permission denied or signed out). `TripQueryCache` remembers which queries the server confirmed as empty and when the plan was last refreshed. Activity snapshots carry the same information.
- One activity snapshot for the whole trip screen (#604): `TripScopeStore` keeps a trip's ViewModels for the life of its navigation entry. Its `TripMapViewModel` observes the activities once for the Plan, Map and Votes tabs. `EndedTripSharingViewModel` stops location sharing once the trip has ended (#576).
- Suggestions (#542, #577, #605): the Suggestion form opens from the Add sheet and then returns to the Votes tab. The Votes tab lists the suggestions from the shared activity snapshot. `SuggestionVoteLineage` checks that a vote belongs to the current round. The trip map shows suggestion pins with their details.
- Incoming trip invitations (#490, #578, #601, #636): the new Trip invitations screen opens from Profile or from an invitation entry in the inbox. `IncomingInvitationsViewModel` lives on the Trips home entry and refreshes Trips home after a join. `sendDirectTripInvitation` writes the invitee's inbox entry in the same transaction as the invitation.
- Trip members (#579, #619): the organizer removes a member through `TripInvitationService.removeMember` and the new `removeTripMember` callable. The owner deletes the trip through the new `TripDeletionService` → `TripDeletionServiceFunctions` and the `deleteTrip` callable, shown in a new diagram row.
- Sign-out: `RoamigoApplication` owns a `FirestoreSession`. `AccountSignOut` cancels the photo and activity syncs, clears the Firestore cache and `TripQueryCache`, and then signs out. `MainActivity` then restarts with a fresh Firestore client.
- Place picker (#538, #539): photos next to the search results, and the city's popular places through `PopularPlaceRepository` → `WikipediaPopularPlaceRepository`, app-wide in `RoamigoApplication`.
- Trips: one organizer rule, `Trip.isOrganizer` (#543); creation times set by the server and place names capped at 256 characters (#556); the creation draft kept across process death (#557); destination ids stored with the trip (#566).
- The diagram now gives the real photo limits: compressed to at most 700,000 bytes, and the rules accept up to 800,000.

#### Sprint 10 (17 Dec 2026)
Synced with `main` @ `ed0407d`, plus PR #653 (marked `[PR #653]` in the diagram), the only open PR. PRs #645, #650, #652, #655, #664, #665, #667 and #669 aren't drawn because they only change the UI or the logic inside existing ViewModels and repositories. Neither are #656, which only changes documentation, and #660, which only removes one-shot reads from the repositories. The diagram shows the target architecture, and the table below lists what is built. Open the image in a new tab to read it.
 
<img width="2823" height="5775" alt="architecture" src="https://github.com/user-attachments/assets/0a9d196e-701d-4da3-bdb1-66b9b229e972" />


| Status | Parts of the diagram |
|---|---|
| **Built on `main`** | Sign-in, Profile (display name, photo and location sharing cards; Notifications with an unread badge; Trip invitations; Log out with a confirmation), Permissions, Trips home (today's date and a countdown, weather chip on the main trip card, joining a trip by code), trip creation (Destination, Dates & travelers, Trip ready; the draft survives process death), the trip screen with tabs Plan, Map, Votes and Photos (a header with the members, a sync chip that says Offline, how many changes wait, Syncing, how many were not sent, or Synced, and the time of the last confirmed refresh; a message after a reconnect that says what was sent; a banner once the trip has ended; and an Add sheet for an activity, a suggestion, a vote or, for the organizer, an invitation), Plan tab (activities by day with a photo of each place, suggestions waiting for votes, weather forecast card, editing an activity, removing it with Undo, an offline banner, and offline changes the server refused, which can be dismissed), Trip members (the organizer invites and removes members; the owner deletes the trip), Trip history (grouped by year, with the countries explored), Explored world, Trip overview map (one pin per trip, labelled with when it is, and a trip list with a photo of each city), Trip map tab (live member locations, activity and suggestion pins with their details, photo markers, directions in an external maps app, the location chip that turns sharing on or off, a message when device location is off), Votes (list, vote, create, close, results, tie resolution and revotes, suggestions to vote on, voter avatars on each option, the number of members who have not voted before closing a vote, a new-vote draft that survives process death, a hint that can be reopened), Photos (capture with the photo's location, offline queue, upload), Friends screen (the newest friends first, a page at a time, with the total), Friends search, Notifications inbox (a new-vote entry opens the trip's Votes tab; an invitation entry opens Trip invitations), Trip invitations (accept or decline a friend's invitation, retry a response that may not have arrived), Invite sheet (Link and Friends tabs), Join trip from a link or a code, Activity form for new and existing activities (works offline), Suggestion form opened from the Add sheet, Place picker (searches around the trip's destination, photos next to the results, the city's popular places). Repositories: Auth, Trip, User (with an in-memory profile cache), Friend, Notification, Destination, VisitedCountry, Activity (an offline layer over Firestore), SuggestionVote, Place, PlacePhoto, PopularPlace, Vote, Photo, Location, Connectivity, TripSync and Weather, plus `TripInvitationService` and `TripDeletionService`. Cloud Functions: vote callables; invitation callables (links, direct invitations, removing a member); trip deletion and email-lookup callables; the location triggers; and the new-vote notification trigger. |
| **Built, not reachable from the app yet** | Nothing: every part of the diagram is used by a screen. |
| **Planned** | Nothing: the diagram has no planned parts. |
| **In an open PR** | The trip you share with each friend, shown on the Friends screen (#653). |
 
**Changes since Sprint 9:** #591, #646, #647, #648, #651, #654, #657, #659, #661, #662, #666 and #671 are merged and drawn. Main changes:
- Trip sync state (#647, #648), shown in a new diagram row: `TripSyncViewModel` observes `TripSyncRepository` → `DefaultTripSyncRepository`, which combines the activity queue, the photo queue, `ConnectivityRepository` and the state of the WorkManager jobs (new device box). The header chip no longer only says that the device is online: it also counts waiting changes and shows *Syncing*, as planned in Sprint 9 (#275). `SentWorkLog` keeps what the activity and photo syncs sent until the trip screen has told the user.
- Activity queue (#646, #648, #666): the Plan tab shows the offline changes the server refused, and the user can dismiss them. Finished entries leave the queue once they are shown or dismissed, or after 7 days. Malformed activity documents are skipped, so the rest of the trip stays readable.
- Friends and profiles (#657): `FriendRepository` loads the newest friends a page at a time, with a new Firestore index, and counts them on the server. `CachingUserRepository` now wraps `UserRepositoryFirestore` and keeps profiles in memory for 10 minutes, per account.
- Votes (#651, #661, #662): `VoterProfilesViewModel` shows who voted for each option, only while the server confirms that the viewer is a member of the trip. `VoteRepository` gains `observeBallotSnapshots` and `observeConfirmedMemberIds`. The close dialog uses them to say how many members have not voted.
- New-vote draft (#671): `CreateVoteViewModel` keeps the draft in `SavedStateHandle`, and a retry reuses the same vote ID.
- Trip overview map (#654): `TripOverviewMapViewModel` now also reads `DestinationRepository`, for the city photos already kept on the phone.
- Trip screen (#591, #659): the Add sheet gains Invite for the organizer, and `TripRoute` is split into shared state, location sharing and a section host.
- In the open PR (#653): `FriendsViewModel` also depends on `TripRepository`, and reads the user's trips once to find the one shared with each friend.
 
Cloud Functions, `firestore.rules` and `database.rules.json` have not changed since Sprint 9.


## 5. UI/UX Design (Figma)
The Figma design for Milestones can be found below : 
* M1 can be found [here](https://www.figma.com/design/MBdvemRiwWcgU1ELe5FVE6/Roamigo-%25E2%2580%2593-UX-Mockup--Copy-?version-id=2410249197984044649&node-id=0-1&p=f&t=bpoCI7ogHxhSagbx-0).
* M2 can be found [here](https://www.figma.com/design/MBdvemRiwWcgU1ELe5FVE6/Roamigo-%E2%80%93-UX-Mockup--Copy-?node-id=2869-656&t=Qdxa9y3k8NHBHUDI-0).
* M3 can be found [here](https://www.figma.com/design/MBdvemRiwWcgU1ELe5FVE6/Roamigo-%E2%80%93-UX-Mockup--Copy-?node-id=3270-5726&p=f).
* Real-user feedback from Sprint 6, and the issues it led to: [Real-user feedback](https://github.com/Swent-Roamigo/Roamigo/wiki/Real-user-feedback).



---

## Milestone deliverables

* M1 APK: [Milestone M1 — APK](https://github.com/Swent-Roamigo/Roamigo/wiki/Milestone-M1-%E2%80%94-APK)
* M2 APK: [Milestone M2 — APK](https://github.com/Swent-Roamigo/Roamigo/wiki/Milestone-M2-%E2%80%94-APK)
* M3 APK: [Milestone M3 — APK](https://github.com/Swent-Roamigo/Roamigo/wiki/Milestone-M3-%E2%80%94-APK)

---

## 6. Team Organization

Each team member should plan approximately **17 hours per week** for SwEnt.

Our approximate target distribution is:

- **12 h** — implementation, testing, documentation, code reviews, task breakdown,
  estimation, and PR management
- **3 h** — team/design/infrastructure work
- **1 h** — Scrum-related work during the week
- **1 h** — Friday Sprint Review, Retrospective, and Planning

This is a guideline rather than a strict allocation.

### Scrum Master & Product Owner

The Scrum Master (SM) and Product Owner (PO) roles rotate between team members
from Sprint to Sprint.

Current role assignments should be visible on the Scrum board.

---
## 7. Risk Planning

Risk planning is used to identify technical and organizational issues that could
affect the development of Roamigo and to define mitigation strategies before these
risks become blockers.

The main risks currently identified by the team are listed below.

### 7.1 Third-Party API and Service Availability

Roamigo depends on several external services and APIs. These services may:

- Have usage limits
- Require payment
- Change their pricing
- Change their availability
- Not provide all the functionality required by the application

#### Mitigation

Before relying on an external service, the team should:

- Research its pricing and usage limits
- Verify that it provides the required functionality
- Test the service early in development
- Prefer services with free tiers suitable for development
- Avoid making core functionality depend too heavily on a single provider where possible

---

### 7.2 External API Integration

Some APIs may be difficult to integrate or may have incomplete or complex
documentation. This could delay development.

#### Mitigation

For important external services, small proofs of concept should be developed early.

These prototypes should verify that:

- The API can be integrated into the Android application
- The required functionality is available
- The API behaves as expected
- Integration complexity is reasonable

Major features should not depend on an external API before its feasibility has been
verified.

---

### 7.3 Offline Functionality

Roamigo should keep important trip information available even when the user does not
have an Internet connection.

Synchronizing local and remote information may introduce inconsistencies.

#### Mitigation

The team should:

- Use Firestore's offline capabilities where appropriate
- Cache essential trip information locally
- Clearly distinguish between functionality that must work offline and functionality
  that requires Internet access
- Test synchronization behavior when the device reconnects

Tickets, reservations, bookings, and important itinerary information should receive
particular attention because travelers may need them without network access.

---

### 7.4 Firebase and Backend Complexity

Authentication, shared trips, user profiles, synchronization, and other collaborative
features introduce backend complexity.

Some team members may also be less familiar with Firebase technologies.

#### Mitigation

Backend functionality should be introduced incrementally.

The team should:

- Start with simple Firebase Authentication functionality
- Begin with basic Firestore operations
- Add synchronization and sharing progressively
- Use the Firebase Emulator when appropriate
- Add automated tests for backend-related behavior where possible

---

### 7.5 Privacy and Security

Roamigo may contain sensitive information, including:

- Travel plans
- User profiles
- Location information

Incorrect permissions or security rules could expose this information to other users.

#### Mitigation

The team should follow these principles:

- Profiles and trips are private by default
- Firestore security rules are defined and tested before sharing functionality is introduced
- Privacy implications are reviewed when implementing social or location-based features

---

### 7.6 Location-Based Traveler Matching

GPS information may be inaccurate, and determining whether travelers are nearby may
be more complex than initially expected.

Location-based matching also introduces privacy concerns.

#### Mitigation

The team should:

- Make location sharing optional
- Avoid exposing precise user locations unnecessarily
- Share only the information required for traveler discovery
- Start with a simplified location model if the full matching system becomes too complex

The first implementation should favor simplicity and privacy over highly precise
real-time matching.

---

### 7.7 Camera and Ticket Storage

Capturing and storing tickets or reservations introduces several potential issues:

- Large image sizes
- Camera permissions
- Storage requirements
- Sensitive documents
- Document-processing complexity

#### Mitigation

The team should:

- Request camera permission only when required
- Compress and store images appropriately
- Restrict document access to the owner or authorized users
- Begin with simple image storage before adding advanced document-recognition features

More advanced recognition functionality, such as OCR, should be introduced
incrementally after basic ticket storage is working reliably.

---

### 7.8 Project Scope

Roamigo combines several significant areas of functionality:

- Travel wallet
- Ticket and reservation management
- Itinerary management
- Offline access
- Maps and routing
- Shared trips
- Expenses
- Traveler discovery and matching

Implementing all of these features within the available development time may be too
ambitious.

#### Mitigation

Project scope is currently considered the **highest-priority project risk**.

The team will therefore develop Roamigo incrementally.

Priority should be given to:

1. Core trip-management functionality
2. Travel wallet functionality
3. Tickets and reservations
4. Important offline functionality
5. Stable backend and synchronization behavior

More advanced functionality, such as traveler matching, may be simplified or
deprioritized if necessary.

The objective is to have the application's core functionality working reliably before
investing significant development time in more complex optional features.

---

## 8. Decision Log

Important decisions made during meetings should be recorded [here](https://github.com/Swent-Roamigo/Roamigo/wiki/Decision-&-Roles-rotation-(SM-and-PO)).

---

## 9. Updating This Wiki

The Wiki should be updated whenever the team makes a decision that affects how other
members are expected to work.

After each team meeting:

1. Identify new decisions.
2. Add them to the relevant section of the Wiki.
3. Add important decisions to the Decision Log.
4. Update architectural sections if the architecture changed.
5. Update conventions or procedures if the team agreed on a new process.

The Wiki should describe the team's **current agreed way of working**, while the
Decision Log provides a history of how important decisions evolved.