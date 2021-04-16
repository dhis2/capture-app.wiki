# PR title

We want title of the pull request to reflect the following:
1. the type of the issue eg `feat`, `fix`, `refactor`, `docs` etc
2. the Jira issue number eg `DHIS2-XXXX`
3. the description of the issue. 

An example of such a title would be `fix: DHIS2-8519 field validation bug …`. By doing so we will have a clear history on the `master` branch.


# Merge agreements

### Developers review
You need at least one approval to merge the PR.

### CI Checks
Best case scenario - all the checks are green. 

There are some cases that this might not be feasible.
The Cypress end-to-end tests run against a real backend instance. If the API has bugs then Cypress tests may fail. We keep track of Cypress known issues in the below table.

| Jira ticket | Known fail    | 
| ------------|:-------------:| 
| [DHIS2-10752](https://jira.dhis2.org/browse/DHIS2-10752) | User interacts with event working lists -> Ensure sharing settings are preserved when updating a working list| 
|     ...     |      ...         | 

### PR Previews
TODO

