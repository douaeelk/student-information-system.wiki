## Week 3 progress

Retrospective summary of Week 3 and the final technical checks.

- Implemented add, list, update, and delete commands in C++ using PostgreSQL transactions.
- Added validation for blank fields and email addresses, with clear messages for duplicate IDs and connection failures.
- Verified the Docker reset procedure and resolved the ShellCheck findings.
- Added nine unit tests for validation and ran them in GitHub Actions alongside the CRUD integration test.
- Added logging for successful operations after the database transaction commits.
- Updated the README, installation guide, and user manual. Published release v1.0 and verified that its Docker image could be pulled.

## Evidence

- [CRUD implementation](https://github.com/douaeelk/student-information-system/pull/11)
- [Validation tests and CI](https://github.com/douaeelk/student-information-system/pull/19)
- [GitHub release v1.0](https://github.com/douaeelk/student-information-system/releases/tag/v1.0)
- [Docker Hub image tags](https://hub.docker.com/r/douaeelkharrat/sis-project-app/tags)