# Permission level

What an actor may do in a [repository](repository.md), on one ladder for every host: none, read,
triage, write, maintain and admin.

Each level is defined by what it allows, not by a host's role. An actor with read can read the
repository. One with write can push to an unprotected branch. One with maintain can change branch
protection or the CI's settings. One with admin can change members. An adapter may leave a level
unused when its host has no such role. Each adapter publishes how it maps its host's roles onto the
ladder, and the mapping errs low.

plow grants nothing that acts below write: every acting step and every `/plow` command needs at
least write; the reads `getTask`, `getAttempt` and `explainConfig` need read. Requirements say "a
person with write permission" rather than naming a host's role. A level held through membership of a
[namespace](namespace.md) counts. A level the adapter cannot read is none when plow grants a right,
and admin when plow checks that the bot, the launcher identity, the trigger identity or the code
host account of a machine identity holds no more than it should. What is known about each host's
roles is in [the host notes](../../../hosts/README.md).
