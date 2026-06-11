# Data Model

Primary entities used by the current feature set:

- Jira
  - jiraId, jiraKey
  - sprintName, ticketType, status
  - createdOn, readyForReviewOn, doneOn
  - sprintStartOn, sprintEndOn
  - assignee, reporter

- User
  - userId
  - firstName, lastName, displayName
  - email
  - organization

- Application
  - app metadata

- Codebase
  - branch and pull request metadata

## Repository Interfaces

- JiraRepository
- UserRepository

## Usage in Metrics

SprintPerformanceService uses JiraRepository data to calculate:

- assigned stories/tasks/bugs
- completed tickets
- completion percentage
- current vs previous sprint delta
