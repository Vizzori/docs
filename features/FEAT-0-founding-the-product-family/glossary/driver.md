# Driver

Whatever calls plow's [steps](step.md) in the order it chooses: a team's continuous integration (CI)
pipeline, a Jenkinsfile, a cron script, or plow's optional daemon.

The driver is where a team's process lives: test-first with a gate, code first and tests after, or code and
tests in two pipelines with two gates are different orders of the same calls. A driver holds no
right that the steps lack. The rules that keep a team safe are held by plow's core and by sluice,
which answer whatever driver calls them and refuse a call that breaks an invariant.

The daemon is a driver like any other. It adds GitLab webhooks, a queue and waiting for a person
without a pipeline restart; without it, the team's pipeline does that work.
