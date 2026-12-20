# 18. Spend is shown by outcome, and nobody is ranked by consumption

Status: proposed
Date: 2026-12-19

## Context

In 2026 an employee of Meta built an internal leaderboard of token consumption, with titles for the
heaviest users. The press reported it, the numbers left the company, and the dashboard was taken
down within two days. The figures it showed, more than 60 trillion tokens in 30 days across about
85,000 people, said how much was spent and nothing about what it bought. A ranking by consumption
rewards consumption: the press called the habit "tokenmaxxing". Research on coding agents also
finds that the same task can cost many times more on one run than on another, so a single run's
spend says little about a team.

What a company needs to steer is the price of a result: what one task that reached a merged pull
request cost, failed attempts and failed tasks included, per team and per kind of work, and who
pays for it.

## Decision

- **Outcome first.** The family's central spend figure is the cost per successful task: everything
  spent on the tasks that ended in a period, divided by those of them that succeeded. plow computes
  it, because only plow knows how tasks end.
- **No consumption ranking.** No operation of sluice or plow lists people ordered by their spend,
  and no statement carries a row per person. A person's own spend is shown to that person and to
  the owners of their team's pool; above the team, people appear only as totals per role group.
- **Showback by default, chargeback by export.** Every team sees its spend against its limits
  during the month, and a closed statement per pool after it. Each pool may name a cost center,
  and a statement exports as comma-separated values (CSV) by cost center; booking it is the
  company's finance's act, not the family's.

## Consequences

- A team is judged by what its tasks cost, not by how much it used; a team that spends more and
  merges proportionally more is not flagged.
- Per-person numbers stay narrow, which limits what a leak can expose.
- A report cannot answer "who spent the most". That question is answered, where it is needed, by
  the anomaly alerts for one person's allowance, which go to that person and their team's owners.
