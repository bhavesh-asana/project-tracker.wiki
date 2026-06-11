# Local Setup

## Prerequisites

- JDK 21
- Maven (or use ./mvnw)
- PostgreSQL

## 1) Clone and enter project

```bash
git clone https://github.com/bhavesh-asanabada/project-tracker.git
cd project-tracker
```

## 2) Configure database

Set values in src/main/resources/application.yml for:

- spring.datasource.url
- spring.datasource.username
- spring.datasource.password

## 3) Configure Jira integration

Set environment variables used by src/main/resources/jira-cloud.properties:

```bash
export JIRA_BASE_URL="https://your-domain.atlassian.net"
export JIRA_EMAIL="you@company.com"
export JIRA_API_TOKEN="your_api_token"
export JIRA_PROJECT_KEY="ENG"
export JIRA_DEFAULT_JQL="project = ENG ORDER BY updated DESC"
```

Optional:

```bash
export JIRA_SPRINT_FIELD_ID="customfield_10020"
export JIRA_POLLING_ENABLED="false"
export JIRA_POLLING_INTERVAL_MS="300000"
```

## 4) Run application

```bash
./mvnw spring-boot:run
```

Default port: 8082

## 5) Run tests

```bash
./mvnw test
```
