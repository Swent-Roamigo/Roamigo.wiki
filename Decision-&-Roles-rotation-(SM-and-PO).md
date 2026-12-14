# Decisions

The decisions done after coach meetings will be done here:

* Warmup : 
    * check the discord channel regularly, be clear about what the app does
* Sprint 1 : 
    * if we swap from Firebase, we'll have to change import in each of model's files
    * hardcoded text should not be in code, in strings.xml
    * the scrumboard should have a "Done in Si" column per sprint
    * clean up the scrumboard
    * link issues and subissues to PRs
* Sprint 2
    * During sprint 4, get external feedbacks from users
    * If an edit is made while offline (stop sharing), need to persist it in memory so that it syncs when connection returns
    * We should explicitly decide what happens when timezones channge: is a startDate the whole day and shouldn't change between timezones?
* Sprint 3
    * Read SM and PO rules carefully
    * Update the figma as some screens are hidden behind other screens
    * Update the architecture diagram as soon as an architectural design change happens
* Sprint 4
    * Focus on invitations and more generally, on the collaborative part of the app
    * For M2, be able to create and view an itinerary
    * We could generate an APK with each fresh branch that was merged to main, so that we have an usable APK after each modification of the main branch
    * Scrum meetings should now go as : PO of current week talks, SM talks about what was done and finally, PO of next week describes the goals of next sprint
    * Get feedbacks from real users on sprint 6 (as a sprint task) and implement those changes in sprint 7
    * After creating a trip, add a button that goes back to the homepage (without needing to view trip details or press the back button)
    * Make a category of tasks (e.g. bugs) that anyone can complete, for those that are dependent (blocked) on their sprint
    * Feedback from Gaël : 
        * There's a missing icon and name for the app when downloaded on a phone
        * The Map shows a black screen on the APK
        * Mapbox modifier can be removed as long as the app isn't published
        * Button for finishing trip creation is missing
        * Vote results are not visible
        * Open votes are not showing, in UX terms, we should put the open votes on the trip details
* Sprint 5
    * Start working on the friends feature, as many features (map, votes, ...) can not be fully tested without it
    * On the map : change markers to distinguish trip destinations from activities (currently both are red)
* Sprint 6
    * Treat the pitch as an advertisement: we should showcase how our app is unique, for example by presenting a group of traveling friends with organizational issues that resolve them using Roamigo. 
    * We need to test the app on real devices, mostly for live members locations and all features related to them.
    * We can provide a fake location to the android emulators, for those who don't have an android device wishing to use location related features.
    * From now on, the work will start to polish the app: improving the UX and linking some of the "independent" features. No one will start to work on an untouched epic.
    * Gaël asked if we wanted to publish the app on the Google Play Store. He warned us that this procedure takes around 1 month. In the heat of the moment, it looked like the team didn't want to go through these procedures.
    * Coaches suggested to simplify the architecture and in particular limiting the amount of external services used by the app. This suggestion was made in case we would publish the app, to simplify 
* Sprint 7
    * We should now focus on finishing user stories instead of trying to add new features to the app, as we are approaching the M3 deadline.
    * Have arrows to the left and right of days on the Plan, to show more clearly they mean days of the trip and you can filter with them
    * For user feedback points, Milos will first filter the ones he think are interesting and not too heavy to implement, and then put them on the scrum board
* Sprint 8
    * No major decisions were done.
    * The epics are starting to get finished (suggestions, invitations and offline mode).
* Sprint 9
    * No decisions were made. We will only perform some small fixes during sprint 10 and we will not attend BOTA.

# Role assignments
## Scrum Master rotation
- ~~Sprint 1 (Week of Oct 5) : Milos~~
- ~~Sprint 2 (Week of Oct 12) : Léo~~
- ~~Sprint 3 (Week of Oct 19) : Ghita~~
- ~~Sprint 4 (Week of Oct 26) : Nikolay~~
- ~~Sprint 5 (Week of Nov 2) : Misha~~
- ~~Sprint 6 (Week of Nov 9) : Erik~~
- ~~Sprint 7 (Week of Nov 16) : Constantin~~
- ~~Sprint 8 (Week of Nov 23) : Milos~~
- ~~Sprint 9 (Week of Nov 30) : Léo~~
- Sprint 10 (Week of Dec 7) : Ghita

## Product owner rotation
- ~~Sprint 1 (Week of Oct 5) : Erik~~
- ~~Sprint 2 (Week of Oct 12) : Misha~~
- ~~Sprint 3 (Week of Oct 19) : Constantin~~
- ~~Sprint 4 (Week of Oct 26) : Milos~~
- ~~Sprint 5 (Week of Nov 2) : Léo~~
- ~~Sprint 6 (Week of Nov 9) : Ghita~~
- ~~Sprint 7 (Week of Nov 16) : Nikolay~~
- ~~Sprint 8 (Week of Nov 23) : Erik~~
- ~~Sprint 9 (Week of Nov 30) : Misha~~
- Sprint 10 (Week of Dec 7) : Constantin