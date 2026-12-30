# Run

One start of one agent or one program for one piece of work, with its own number, limit and pass.

When the same agent is started again, that is a new run. So a review with one reviewer can have
eight runs: three parts of a change, the joints between them, and the verifying of what was found.
Each run knows which one it grew out of and why. Together they are the graph of the task.

A run is lost when its doer is gone and nothing says how it ended. A model that did not answer is no
loss: there the doer says how the run ended. A run that ended together with the service is
interrupted, and not lost.

An agent on a machine may start others inside it. For the [core](core.md) that is one run.
