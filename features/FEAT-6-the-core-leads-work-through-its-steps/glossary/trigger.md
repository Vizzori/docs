# Trigger

What starts a [task](task.md): its name, when and where it starts, for whose money, and which
[flow](flow.md) or which agent. "Review" is a trigger. An agent of a person's own that looks at pull
requests has another one.

A round, a press of a button and a comment are not three triggers. They are three ways to ask for the
work of one. For each commit of a pull request a trigger has one task, and exactly one trigger may
write into the pull request.
