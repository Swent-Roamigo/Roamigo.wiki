# Onboarding: your first contribution

This page takes a new teammate, or a fresh AI agent, from nothing to a merged pull request without asking anyone. Each step links to the page with the detail.

## 1. Get the project running (about 30 minutes)

1. Install Android Studio (with an Android SDK), Node 24 and the [Firebase CLI](https://firebase.google.com/docs/cli).
2. Clone [Swent-Roamigo/Roamigo](https://github.com/Swent-Roamigo/Roamigo/blob/main/README.md) and open it in Android Studio.
3. Put `google-services.json` into `app/` (get it from the team; it is git-ignored and never committed).
4. Add the Mapbox public token as `MAPBOX_ACCESS_TOKEN` in `local.properties` (git-ignored) or as an environment variable.
5. Run `./gradlew assembleDebug` (on macOS or Linux, `chmod +x gradlew` first if it says permission denied), then run the app on an emulator.

Details: [README, Getting started](https://github.com/Swent-Roamigo/Roamigo/blob/main/README.md#getting-started).

## 2. Understand the shape of the code (about 20 minutes)

Read [Architecture](Architecture) and [AGENTS.md](https://github.com/Swent-Roamigo/Roamigo/blob/main/AGENTS.md). Three things to remember: MVVM with `FeatureRoute -> FeatureScreen`, repositories behind interfaces, and membership changes only through Cloud Functions.

## 3. Pick a task

If you have no issue yet, open an issue describing it first (a missing test for a date or time-zone edge is a good start); every pull request needs a linked issue. Otherwise look for issues labelled [`good first issue`](https://github.com/Swent-Roamigo/Roamigo/labels/good%20first%20issue) or take one from the [Scrum board](https://github.com/orgs/Swent-Roamigo/projects/1) that is in the current Sprint, unassigned, and has acceptance criteria. Comment on the issue that you take it. If the criteria leave a product decision open, ask in a comment on the issue and wait for the Product Owner's answer before you code.

## 4. Do the work

- Create a branch: `feature/<short-description>` (see [Creating branches and writing pull requests](Creating-branches-and-writing-pull-requests)).
- Write the change and its tests together. See [Testing and CI](Testing-and-CI).
- Run `./gradlew ktfmtFormat` and `./gradlew check`.
- Working with an AI agent? Open the repository in Claude Code; it follows the [Agentic pipeline](Agentic-Pipeline) by itself.

## 5. Open the pull request

Use the template, start with `Closes #<issue>` or `Part of #<issue>`, list the commands you ran, and open it as a draft until CI and Sonar are green. Do not set priority labels. Request a review from a teammate on the pull request itself; reviewers are notified by GitHub.

## 6. Review and merge

At least one teammate approves, with all checks green, following the [review checklist](https://github.com/Swent-Roamigo/Roamigo/blob/main/docs/review-checklist.md). Answer review remarks, then merge and delete the branch.

## How to ask for help

All questions go through GitHub, so anyone can follow and answer them, including people outside the team: comment on the issue for what to build, on the pull request for how, and open a draft pull request early when you want feedback on code. Team chats are for the team's own coordination; a decision made there must be written back to the issue.

## If you are stuck

| Problem | Where to look |
|---|---|
| Build fails with `google-services.json` or SDK errors | Step 1; both files are local and git-ignored |
| Emulator port already in use (often 9000) | [Testing and CI, Firebase emulators](Testing-and-CI#firebase-emulators) |
| CI is red | [Testing and CI, Reading a failed run](Testing-and-CI#reading-a-failed-run) |
| Unsure what a rule means | [AGENTS.md](https://github.com/Swent-Roamigo/Roamigo/blob/main/AGENTS.md), then comment on the issue or the pull request |
