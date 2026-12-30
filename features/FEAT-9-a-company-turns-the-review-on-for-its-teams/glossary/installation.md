# Installation

One running vizzori service with its database, for one company or a part of it. It has settings of its
own, which only whoever runs the service can change: which repositories it works for, the
[team](team.md) of each, the models that are allowed, the paths that are never sent to a model, the
limits for a month, the time zone in which a day and a month begin, and how many runs go on at once.

In the settings store they are values of the company [level](../../FEAT-8-the-settings-store/glossary/level.md) that
no level below can set.

The settings of a repository are something else. A team changes them, and they only choose within what
the installation allows.
