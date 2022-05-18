# PR title

We want title of the pull request to reflect the following:
1. the type of the issue eg `feat`, `fix`, `refactor`, `docs` etc
2. the Jira issue number eg `DHIS2-XXXX`
3. the description of the issue. 

An example of such a title would be `fix: DHIS2-8519 field validation bug …`. By doing so we will have a clear history on the `master` branch.

# Indicate that your PR is ready for review

## Open PRs 
![image](https://user-images.githubusercontent.com/4181674/115400565-57f01f00-a1e1-11eb-879e-462ee343fcf4.png)
When a PR os Open _and_ has reviewers assigned to it, it is indicated that it is ready for review.

## Draft PRs
![image](https://user-images.githubusercontent.com/4181674/115400512-47d83f80-a1e1-11eb-8515-61dff5847637.png)
In case a PR is on Draft stage, it is indicated that the PR is not ready to be reviewed. This is the case even when reviewers have been assigned to it.

# Merge agreements

## Developers review
You need at least one approval to merge the PR.

## Resolve conversation
The reviewer is in charge to click the "Resolve conversation" button once a solution was agreed upon and/or implemented. 

## CI Checks
The Cypress end-to-end tests run against a real backend instance. If the API has bugs then Cypress tests may fail.

All Cypress tests need to pass for the app to be published.

### Cypress tests to follow up on (the tests are commented out from our code base) 
| Jira ticket | Known fail    | Version | 
| ------------|:-------------:|:-------------:|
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
| DHIS2-12620 | User interacts with event working lists -> Show only events assigned to anyone using the predefined working list | 38 |
| DHIS2-12620 | User interacts with event working lists -> Show only events assigned to anyone using the filter | 38 |
| DHIS2-12620 | User interacts with event working lists -> Show only active events assigned to anyone using the filter | 38 |
| DHIS2-13287 | Smoke test login with different users -> Login with user english (todo rollback the commit [608ba6053aa588f56a05070e7a1f26cd6eae2768](https://github.com/dhis2/capture-app/commit/608ba6053aa588f56a05070e7a1f26cd6eae2768) ) | 39|
## PR Previews
TODO

