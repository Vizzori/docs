# Task

One piece of work that the [core](core.md) leads through a [flow](flow.md), from its first entry in
the journal to its end. In a review it is the review of one commit of a pull request. Another
[trigger](trigger.md) gets a task of its own for the same commit.

A task has its own money and its own limit on time. It holds many [runs](run.md), and when something
failed that can pass, more than one [try](try.md). It ends once and is not opened again: whoever asks
for the same commit later gets a new task.
