# Jira Cloud Integration

## Configuration Source

File: src/main/resources/jira-cloud.properties

Properties:

- project-tracker.jira.base-url
- project-tracker.jira.email
- project-tracker.jira.api-token
- project-tracker.jira.project-key
- project-tracker.jira.default-jql
- project-tracker.jira.sprint-field-id
- project-tracker.jira.max-results
- project-tracker.jira.polling-enabled
- project-tracker.jira.polling-interval-ms

## Authentication

Jira Cloud API calls use Basic auth with:

- Atlassian account email
- Atlassian API token

## Sync Behavior

- Uses Jira REST API /rest/api/3/search
- Fetches paginated issues based on JQL
- Maps issue fields:
  - id/key
  - type/status
  - created/resolution date
  - sprint metadata
  - assignee/reporter
- Upserts into local Jira and User tables

## Recommended First Validation

1. Set Jira environment variables.
2. Start app.
3. Call POST /api/integrations/jira/sync.
4. Call sprint metrics endpoint for two sprint names.
