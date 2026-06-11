# CI/CD Workflows

Workflow files are under .github/workflows.

## PR Build

File: pr-build.yml

- Trigger: pull_request to main
- Steps:
  - checkout
  - setup JDK 21
  - run ./mvnw verify

## Merge Build

File: merge-build.yml

- Trigger: push to main
- Steps:
  - checkout
  - setup JDK 21
  - run ./mvnw verify

## Auto Tag

File: auto-tag.yml

- Trigger: push to main
- Computes next SemVer-style tag (vMAJOR.MINOR.PATCH)
- Creates and pushes tag
- Uses contents: write permission

## Notes

- Build workflows currently have no Postgres service container configured.
- If integration tests require DB, a service container can be added back in a dedicated test workflow.
