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
|  | User can navigate back and forward between the enrollment event edit page and the enrollment page  | 40 | Frontend
|  | User can save a Sputum smear microscopy test without completing  | 40 | Frontend
|  | User can complete a Lab monitoring Event  | 40 | Frontend
|[DHIS2-17516](https://dhis2.atlassian.net/browse/DHIS2-17516) | User interacts with event working lists > Show events ordered ascendingly by report date | 42 | Frontend |


