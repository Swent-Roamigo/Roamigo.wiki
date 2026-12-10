# Architecture

The overview, with a diagram of the layers, is in the [repository docs](https://github.com/Swent-Roamigo/Roamigo/blob/main/docs/architecture.md). This page records the **hard parts** of the design: the places where the obvious approach did not work and what we do instead. The dated diagrams of each Sprint are in the [Handbook](Home#architecture-diagrams).

## The layers in one minute

`ui/<feature>` (Compose Route, Screen, ViewModel) talks only to `model/<domain>` repository interfaces. Implementations talk to Firestore, the Realtime Database, Cloud Functions, Mapbox, Wikipedia and Open-Meteo. UI and ViewModels never see those types, so every ViewModel is tested with a fake.

## Hard part 1: who is in a trip

**Problem.** If a client could edit a trip's `memberIds`, anyone could add themselves to any trip and read its locations and photos.

**Solution.** A client may create a trip with itself as the only member and write the matching `OWNER` member document, under strict rules (the server sets the timestamps). After that, only Cloud Functions change membership: `firestore.rules` refuses client writes to `memberIds` and to `trips/{id}/members` for existing trips. A user joins through `acceptTripInvitation`, which adds them to `memberIds` and creates the member document in **one transaction**. An invitation token is 16 random bytes; unknown, revoked and expired codes all answer `not-found`, so codes cannot be probed. A trip holds at most 10 members. Details: [Trip invitations](https://github.com/Swent-Roamigo/Roamigo/blob/main/docs/trip-invitations.md).

**Consequence for developers.** Anything that changes members (invite, join, remove) is a callable with a backend test for the allowed case **and** the refused case. Hiding a button in the UI is never enough.

## Hard part 2: live locations without leaking them

**Problem.** Location updates are frequent, and the Realtime Database rules cannot look at Firestore to see who is a member.

**Solution.** A Firestore trigger, `syncTripMember`, mirrors membership into `tripMembers/{tripId}/{uid}` in the Realtime Database whenever `trips/{id}/members/{uid}` changes. The rules for `locations/{tripId}/{uid}` check that mirror: only that member can write their own position (with latitude, longitude and `updatedAt` equal to the server time), and only trip members can read. Clients cannot read or write the mirror.

Sharing is optional and visible: the user turns it on per trip and the app publishes a position every 20 seconds. A scheduled function, `purgeStaleLocations`, runs every 15 minutes and deletes positions older than one hour, which covers a phone that lost power before it could stop sharing. Signing out stops sharing first.

## Hard part 3: photos without Cloud Storage

**Problem.** Cloud Storage needs a paid Firebase plan.

**Solution.** Photos are compressed JPEG bytes inside Firestore documents at `trips/{tripId}/photos/{photoId}`. The client compresses to at most 700,000 bytes (`BitmapPhotoCompressor`); the rules accept up to 800,000 bytes. Both leave room for metadata under Firestore's 1 MiB document limit. Only trip members can read or upload.

A photo taken offline is first stored in an on-device queue (`DataStorePhotoQueue`) and uploaded by a background worker (`PhotoSyncWorker`) when the network returns, so the camera works without a connection. If photos ever move to Cloud Storage, `storage.rules` must keep them member-only.

## Hard part 4: votes that cannot be forged

**Problem.** Rules cannot count ballots or decide a tie.

**Solution.** Ballots are one document per member under the vote. A tie is resolved by the owner through `resolveVoteByOwner`, and a revote through `createRevote`; both run server-side with an Admin transaction that checks owner, tie and transition. The trip-end policy and its limits are written down in [functions/README](https://github.com/Swent-Roamigo/Roamigo/blob/main/functions/README.md).

## Hard part 5: working offline

**Problem.** A trip is planned and lived mostly where the network is poor, and two people can change the same activity while one of them is offline. The app must stay usable, must never show unconfirmed data as confirmed, and must not lose or duplicate a change.

**Solution.**

- **Reads say where they come from.** Repositories return a `TripReadResult` (server confirmed, cached, unavailable offline, permission denied, signed out) instead of a bare value, so a screen can show the *Synced* or *Offline* chip and the time of the last confirmed refresh. A small `TripQueryCache` remembers which queries the server confirmed as empty. Everything is keyed by account and cleared on sign-out, so two accounts on one phone never see each other's trips.
- **Writes go through a durable queue.** Creating, editing and removing an itinerary activity offline saves the change in `ActivityCreationQueue`, and a WorkManager job (`ActivityCreationSync`) replays it in order when the network returns. A creation keeps its ID and a change keeps its operation ID, so a replay after a lost response never duplicates it. An edit sends only the fields the user changed, so two people editing different fields do not overwrite each other. A change the server refuses (access lost, invalid, conflicting, activity deleted) keeps a final status instead of being retried forever.
- **Removal can be undone.** A removed activity is hidden at once and can be restored for five seconds; the removal is saved with its deadline, so it survives closing the app.
- **Photos** use their own on-device queue and background worker (hard part 3), the **forecast** is cached on the phone, and popular places and place photos fall back gracefully when Wikipedia is unavailable.

**Consequences for developers.** A new offline write needs a test for the replay after a lost response, a test for the refused case and a test that sign-out stops it. The full design, with the conflict rules and the accepted limitations, is in [docs/offline.md](https://github.com/Swent-Roamigo/Roamigo/blob/main/docs/offline.md). Risk planning for offline use is in the [Handbook](Home#73-offline-functionality).

## Hard part 6: external services that fail

Mapbox, Wikipedia and Open-Meteo can be slow, rate limited or down. Repositories validate what they receive, run off the main thread, and return a typed failure the ViewModel turns into a message with a retry. After a refusal, Wikipedia is left alone for a while instead of being asked again on every keystroke. Tests use fakes; nothing in CI calls a live billable service.

## Where to go next

[Testing and CI](Testing-and-CI) · [Agentic pipeline](Agentic-Pipeline) · [Onboarding](Onboarding)
