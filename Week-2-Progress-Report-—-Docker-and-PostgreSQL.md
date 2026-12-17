## Week 2 progress

Retrospective summary of the work completed during Week 2.

- Set up PostgreSQL in Docker with a named volume for persistent storage.
- Built the C++ application image and connected it to PostgreSQL over a private Docker network.
- Added Bash scripts to start and stop the project and check its status.
- Used `pg_isready` to wait for PostgreSQL before starting the application.
- Published the initial `v0.1` application image for Linux ARM64.

## Evidence

- [Docker documentation pull request](https://github.com/douaeelk/student-information-system/pull/10)
- [Docker Hub image tags](https://hub.docker.com/r/douaeelkharrat/sis-project-app/tags)