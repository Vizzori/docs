# Permission level

What an actor may do in a [repository](repository.md), on one ladder for every host: none, read,
triage, write, maintain and admin.

plow grants nothing that acts below write: every acting step and every `/plow` command needs at
least write; the reads `getTask`, `getAttempt` and `explainConfig` need read. Requirements say
"a person with write permission" rather than naming a host's role. A level held through
membership of a [namespace](namespace.md) counts. A level the adapter
cannot read is none when plow grants a right, and admin when plow checks that the bot, the
launcher identity, the trigger identity or the code host account of a machine identity holds no
more than it should. Each adapter publishes how it maps its host's roles onto the ladder,
and the mapping errs low.

| Host | Mapping onto the ladder | Adapter |
|---|---|---|
| GitLab | no membership, Minimal Access, Guest and Planner are none; Reporter and every other role below Developer is read; Developer is write; Maintainer is maintain; Owner is admin | this feature |
| GitHub | the ladder follows GitHub's repository roles | a later feature |
| Bitbucket Cloud | repository read, write and admin; which of them may approve and merge is to be confirmed | a later feature |
