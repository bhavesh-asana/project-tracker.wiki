# Project Overview

Project Tracker is a Spring Boot backend focused on engineering activity reporting.

It centralizes Jira issue activity and computes sprint metrics that engineering managers can query on demand.

## Core Capabilities

- Jira Cloud issue sync into local storage.
- Sprint performance metrics for current vs previous sprint.
- Per-user assignment and completion percentages.
- Optional background polling for Jira sync.

## Tech Stack

- Java 21
- Spring Boot 3.x
- Spring Data JPA
- PostgreSQL
- Maven Wrapper
- GitHub Actions for CI/CD

## Repository Structure

- src/main/java: application code
- src/main/resources: configuration and SQL schema files
- src/test/java: tests
- .github/workflows: CI/CD workflows
