# Architecture

```mermaid
flowchart TD
    A[API Clients] --> B[Spring Boot Controllers]
    B --> C[SprintPerformanceService]
    B --> D[JiraSyncService]
    D --> E[JiraCloudClient]
    E --> F[Jira Cloud REST API]
    C --> G[JiraRepository]
    D --> G
    D --> H[UserRepository]
    G --> I[(PostgreSQL)]
    H --> I
```

## Layers

- Controllers
  - SprintPerformanceController
  - JiraIntegrationController
- Services
  - SprintPerformanceService
  - JiraSyncService
  - JiraCloudClient
- Data Access
  - JiraRepository
  - UserRepository
- Persistence
  - PostgreSQL via JPA

## Runtime Flow

1. Jira sync endpoint is triggered manually or via scheduler.
2. JiraCloudClient fetches issues from Jira Cloud using JQL.
3. JiraSyncService maps issues and upserts Jira/User records.
4. Metrics endpoint aggregates local issue data by sprint and user.
