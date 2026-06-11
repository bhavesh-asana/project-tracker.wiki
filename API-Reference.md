# API Reference

## Health / Base

Application default port: 8082

## Sprint Performance

Endpoint:

GET /api/metrics/sprint-performance?currentSprint={current}&previousSprint={previous}

Example:

```bash
curl "http://localhost:8082/api/metrics/sprint-performance?currentSprint=Sprint%2012&previousSprint=Sprint%2011"
```

Response includes:

- currentSprint summary
- previousSprint summary
- users array with stories/tasks/bugs, completion %, and delta
- higherCompletionUsers
- lowerCompletionUsers

## Jira Sync

Endpoint:

POST /api/integrations/jira/sync

Optional query:

- jql

Example:

```bash
curl -X POST "http://localhost:8082/api/integrations/jira/sync?jql=project%20%3D%20ENG%20ORDER%20BY%20updated%20DESC"
```

If jql is not provided, the service uses:

1. project-tracker.jira.default-jql
2. project-tracker.jira.project-key (to build fallback JQL)
