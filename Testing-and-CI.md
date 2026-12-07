# Testing and CI

Commands, layers and examples are in the [repository's testing guide](https://github.com/Swent-Roamigo/Roamigo/blob/main/docs/testing.md); how CI is timed is in [ci-performance](https://github.com/Swent-Roamigo/Roamigo/blob/main/docs/ci-performance.md). This page is the short version plus the parts that confuse newcomers.

## What CI runs on every pull request

| Job | What it does | Typical failure |
|---|---|---|
| **Checks** | ktfmt, build, lint, JVM unit and Compose tests | Formatting (run `./gradlew ktfmtFormat`), a failing test |
| **Connected tests (shards 0 to 2)** | Instrumented and end-to-end tests on an Android emulator next to the Firebase emulators; shard 0 also runs the backend tests in `tests/firestore` | A flaky emulator boot (one automatic retry), a rules or function regression |
| **Coverage report** | Merges JaCoCo from all shards | Needs every shard to have uploaded its data |
| **Sonar** | Quality gate on new code | Coverage of new code below **95%**, new issues |
| **CI** | The gate that summarises the others | Red when any job above is red |
| **PR priority** | Copies the linked issue's priority to a label | No linked issue, or the issue has no priority |

A pull request is mergeable only when all of them are green on its **current head**. A new push or a merge of `main` restarts them.

## Firebase emulators

Tests use the project `demo-roamigo`, so they never touch real data. Ports are in `firebase.json`: Auth 9099, Firestore 8080, Realtime Database 9000, Functions 5001, UI 4000.

```
npm ci --prefix functions
npm --prefix functions run build
export VOTE_FUNCTIONS_URL=http://127.0.0.1:5001/demo-roamigo/europe-west1
firebase emulators:exec --only auth,database,firestore,functions --project demo-roamigo \
  'node --test tests/firestore/*.test.mjs'
```

**Port already in use (usually 9000, held by Docker).** Do not stop the other program. Copy `firebase.json` to `firebase.local.json`, change that port, and add `--config firebase.local.json`. Never commit the copy.

## Reading a failed run

1. Open the failed job and find the first red step, not the last.
2. **Checks**: the Gradle output names the failing test or the ktfmt file.
3. **Connected tests**: download the shard's log artifact. A first-attempt failure that passes on retry is a flaky emulator; if the same test fails twice it is a real failure.
4. **Sonar**: open the pull request's Sonar link; it lists the uncovered new lines per file. Add tests for those branches (failure, cancellation, empty, refused) rather than excluding files.
5. Fix, push, and wait for all checks again.

## What we test, and why

| Layer | Proves |
|---|---|
| JVM unit and Compose tests (`app/src/test`) | ViewModel logic, screens as a function of state, repositories against fakes |
| Emulator tests (`app/src/androidTest`) | Repositories against real Firestore, Auth, RTDB and Functions emulators |
| End-to-end tests | A whole journey: sign in, create a trip, check the profile, sign out; create a vote, change a ballot, no duplicates |
| Backend tests (`tests/firestore`) | Security rules and callables, including **refusals** (non-member, non-owner, expired code, member limit) |
| Script tests | The workflow scripts and the agent guard hook |

We favour tests of failure and recovery over happy paths: a request that fails keeps the user's data and offers a retry; a second tap while a request runs sends one request; a response lost after the server applied the change leaves consistent data. Dates are tested at day, month and year edges and across time zones with an injected `Clock`.

Reproducing the checks locally: `./gradlew ktfmtCheck assembleDebug lintDebug check --build-cache`.
