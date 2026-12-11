# Protected path

A path in a target repository that a patch may not touch; a patch that touches one is refused
before it is pushed.

The list covers at least: the continuous integration (CI) definition of every CI that can build the
repository and every file it includes (what the configured CI port lists for its CI, plus, whatever
CI is configured, the CI definition paths of every CI a platform adapter or a workload identity
profile names, such as `.gitlab-ci.yml`, `.github/`, `.circleci/`, `Jenkinsfile` and
`azure-pipelines.yml`, and of any other CI the team names), CODEOWNERS, scripts that CI calls, dependency manifests and lock files, existing tests and test
configuration, Dockerfiles and Git hooks, scanner configuration and suppression files, agent
instruction files and folders, plumb rule files, `loam.json`, spec folders (`.kiro/`, `openspec/`,
`specs/`, `.specify/`, a loam docs repo), generated Gherkin, plow's config files, and any path the
team adds. A [spec-source adapter](spec-source-adapter.md) names its own spec folders, and they
become protected paths too.

The check is one of plumb's [model-free checks](model-free-checks.md). A change that really needs a
protected path is made by a person.
