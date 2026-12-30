# 22. People manage the platform in the console, and the core applies what they change

Status: replaced on 2026-12-30. Changes go into the settings store and not into a config repository ([0030](0030-settings-agents-skills-and-flows-live-in-the-closed-parts-database.md)). That a change is in force at once, and that a weaker one needs a fresh sign-in and a second person, is in [0019](0019-the-console-holds-no-right.md) now. The text below describes the console of plow, which is not built
Date: 2026-12-20

## Context

People who run the platform want for it what Rancher gives for Kubernetes: one place with sign-in,
roles, everything that is installed, and buttons that work at once.

An earlier draft made every change a pull request that somebody else reviews, and called that
protection. It protects little. A company has one sign-in, so whoever takes an administrator's
account has the code host too, and with an owner's rights there can switch the review off. What is
worth protecting against is different:

| What was taken | A pull request | What helps |
|---|---|---|
| an administrator's account | hardly helps | a second factor at the provider, a second person for the few changes that matter most |
| the console's server, through a fault in it or in a library | helps, and is more than needed | a console that holds no credential of its own ([0019](0019-the-console-holds-no-right.md)) |
| an agent, through text it read | helps | an agent that has no way to the config at all |

## Decision

- **A change made in the console is in force at once.** The console sends it to plow's core with the
  person's own token. The core checks the person's role, writes the change and applies it.
- **The company's config repository stays the only source of truth.** The core writes each change
  there as one commit that names the person and the reason. History and undo come from git, and a
  change made in git directly works as it did.
- **A part of the sealed core writes it, with an identity of its own**, the config writer. It can
  write the config repository and nothing else. The bot-applier, which pushes what agents wrote,
  cannot write the config, so no text an agent read can raise a limit.
- **A few changes ask for more.** Making somebody a platform administrator or the security owner,
  raising the company's limit, loosening a bound, letting a team merge its own tasks, changing which
  code host account a person is, and switching the second confirmation off need a sign-in made in the last five minutes, which the core checks itself. A
  company can also ask for a second administrator's confirmation, in the console. That is off by
  default: with one administrator there is nobody to confirm.
- **What Rancher has, and what is here:**

  | In Rancher | Here |
  |---|---|
  | authentication provider | one OIDC issuer ([0021](0021-people-sign-in-with-openid-connect-only.md)) |
  | global, cluster and project roles | roles with the scope company, team or pool |
  | the list of clusters, importing one | the installation's parts with their versions; the readiness of a repository, step by step |
  | editing settings | the same, kept in git |
  | upgrading a cluster | outside the console, in the deployment |
  | a shell on a cluster | nothing |

- **The console upgrades nothing.** An upgrade replaces the sealed core, and whoever can replace
  the core holds every right the core has.

## Consequences

- The core gains a right it did not have: to write the config repository. Its identity needs the
  `maintain` level there, because a protected branch refuses a push from anyone below it.
- Whoever takes the console's server can do what the people signed in at that moment can do, until
  their sessions end, apart from the changes that need a fresh sign-in. If such a person signs in
  afresh while the server is taken, that sign-in can be misused too.
- Whoever takes an administrator's account can change the platform. A second factor at the identity
  provider is the protection, and the documentation has to say so plainly.
- An installation may leave the config writer out. The console then hands the person a patch.
