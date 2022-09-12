# PR title

The title of the pull request needs to follow the [commitlint](https://github.com/conventional-changelog/commitlint/#what-is-commitlint) pattern. You also need to add the Jira issue number [DHIS2-XXXXX]. An example of such a title would be 
- `fix: [DHIS2-8519] field validation bug …`. 

By doing so we will have a clear history on the `master` branch. 

# Merge agreements

## Developers review
You need at least one approval from the developers.

## QA review
You need at least one approval from the QA. See more details on the [Testing and QA workflow](https://github.com/dhis2/capture-app/wiki/Testing-and-QA-workflow)

## Resolve conversation
The reviewer is in charge to click the "Resolve conversation" button once a solution was agreed upon and/or implemented. 

## CI Checks
The Cypress end-to-end tests run against a real backend instance. If the API has bugs then Cypress tests may fail.

All Cypress tests need to pass for the app to be published.

### Cypress tests to follow up on (the tests are commented out from our code base) 
| Jira ticket | Known fail | Version | Cause (backend, frontend, test) |
| ------------|:-------------:|:-------------:|:-------------:|
| TECH-862 | User interacts with tei working lists -> User opens the default working list for a tracker program | 38, 36 |
| TECH-862 | User interacts with tei working lists -> Show only teis with completed enrollments using the predefined working list | 38, 36 |
| TECH-862 | User interacts with tei working lists -> Show only teis with completed enrollments using the filter | 38, 36 |
| TECH-862 | User interacts with tei working lists -> Show only teis with active enrollments and unassinged events using the filter | 38, 36 |
| TECH-862 | User interacts with tei working lists -> Show only teis with first name containig John using the filter | 38, 36 |
| TECH-862 | User interacts with tei working lists -> Show next page | 38, 36 |
| TECH-862 | User interacts with tei working lists -> Show next page then previous page | 38, 36 |
| TECH-862 | User interacts with tei working lists -> Show next page then first page | 38, 36 |
| TECH-862 | User interacts with tei working lists -> Show 10 rows per page | 38, 36 |
| TECH-862 | User interacts with tei working lists -> Show teis ordered ascendingly by first name | 38, 36 |
| | | |
| TECH-862 | User interacts with Stages and Events Widget -> User can view the list of events | 38 |
| | | |
| TECH-862 | User interacts with Enrollment event page-> User can navigate back and forward between the enrollment event edit page and the enrollment page | 38 |
| DHIS2-13287 | Smoke test login with different users -> Login with user english (todo rollback the commit [608ba6053aa588f56a05070e7a1f26cd6eae2768](https://github.com/dhis2/capture-app/commit/608ba6053aa588f56a05070e7a1f26cd6eae2768) ) | 39|
| DHIS2-13676 | User interacts with event working lists -> Show only events where age is between 10 and 20 using the filter | 38, 39 |
| DHIS2-13676 | User interacts with event working lists -> Ensure sharing settings are preserved when updating a working list | 38, 39 |
| TECH-1409 | User creates a new entries from the registration page -> New person in Tracker Program > Submitting the form with empty visit date throws validation error | 38, 39 |
| TECH-1409 | User creates a new entries from the registration page -> Go to enrollment event when Open data entry form after enrollment is checked | 38, 39 |
| TECH-1409 | User interacts with Search page -> Searching using unique identifier returns results | 38, 39 |
| TECH-1409 | User interacts with Search page -> Searching using attributes in Tracker Program navigates user to the dashboard view | 38, 39 |
| TECH-1409 | User interacts with tei working lists -> The TEI custom working can be shared | 38, 39 |
| TECH-1409 | User interacts with tei working lists -> The admin user can optin to use the new Enrollment Dashboard | 38, 39 |
