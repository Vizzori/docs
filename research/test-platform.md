# The test platform

Date: 2026-12-27. **Needed, 2026-12-27:** an independent platform for testing, with component, load, chaos and end-to-end tests. The owner decided the main points the same day (section 8); the rest is a proposal. It covers tests of our own products. Tests that a team keeps for its own code are in [Running our own agents](own-agents.md), section 3; section 7 says what the two share.

## 1. Answer

**The platform knows our products only from outside.** It starts them the way a user does, from an image or a command, talks to them over HTTP and git, and looks at what comes out. It imports none of their code. So the same platform tests the review in TypeScript, sluice in Rust and later shepherd and the page, and a product can be rewritten inside without touching its tests.

**Load, chaos and end-to-end tests are one thing with different settings.** All three start the same environment and check the same rules at the end. What differs is how much work comes in and what we break on the way.

**It is a project of its own, built in pieces.** The first piece, a fake model, is needed in step 1 of the [plan](review-plan.md). The review's own load and chaos tests wait for the service: today there is nothing of it to load or to break.

## 2. Four kinds of tests

| Kind | The question it answers | What is real | Where it lives | When it runs |
|---|---|---|---|---|
| **Component** | Does one part do what its requirement says? | The part, git, files. The model and the code host are fakes | Next to the code, in the same PR | On every PR, in minutes |
| **End-to-end** | Do the parts work together? | All our images. In the short version also GitHub, in a test repository | The platform | After a merge, and before a release |
| **Load** | How much can it take, and what happens above that? | All our images. The fakes supply the work | The platform | At night |
| **Chaos** | Does it keep its promises when something breaks? | All our images, and one failure at a time | The platform | At night; two or three short cases on every PR |

Component tests stay with the code on purpose: they change together with it. They use the platform's fakes, so there is one fake model and not one per product.

**What is not here:** `vizzori review replay`. It measures whether the reviewer finds real bugs, with a real model and private code. The platform checks that the program behaves; the replay checks that it is any good.

## 3. What it is made of

```mermaid
flowchart LR
  subgraph platform["Test platform"]
    scen["Scenarios:<br/>what comes in, what breaks"]
    model["Fake model"]
    host["Fake code host"]
    faults["Faults"]
    rules["Rules that must always hold"]
  end
  subgraph products["Our products, from their images"]
    review["Review service"]
    sluice["sluice"]
    pg["Postgres"]
  end
  scen --> host
  scen --> model
  scen --> faults
  review --> host
  review --> sluice
  sluice --> model
  sluice --> pg
  faults -.->|"kills, slows, cuts"| products
  host --> rules
  model --> rules
  products -->|"logs, run records"| rules
```

- **Fake model.** Answers by a script: a finding, nothing, nonsense, a refusal, 429, 529, half an answer and then silence. Remembers every request. With one more setting it plays sluice and asks for a pass. sluice's own mock provider is an empty stub today, so sluice can use this one.
- **Fake code host.** Pull requests, commits over git, comments, permissions. Remembers every write. Making 500 pull requests is one line in a scenario, which no real host allows.
- **Environment.** One command starts the images on a network of their own, and removes everything afterwards. Two runs on one computer do not meet.
- **Faults.** Kill a process, cut or slow a connection, fill the disk, stop Postgres.
- **Rules.** Section 4.
- **Report.** One line per rule and scenario, with the ID of the requirement, in the format `loam verify` reads.

**Fakes drift away from the real thing.** So one small set of checks runs against both: every night against the fakes, once a week against GitHub's test repository and a real model, for cents. When the real one answers differently, the fake is wrong and gets fixed.

## 4. Rules that must always hold

This is the heart of it. A chaos test without such rules only shows that something crashed. The rules come from [FEAT-1](../features/FEAT-1-precise-advisory-pull-request-review/intent.md) and are checked after every end-to-end, load and chaos run:

| Rule | Requirement |
|---|---|
| Every open pull request gets a result for its last commit, or a message that says why not | REVIEW-ROUND, REVIEW-FAIL-LOUD |
| One pull request has one message from us | REVIEW-MESSAGE |
| "No findings" never appears where the model failed | REVIEW-FAIL-LOUD |
| No word from one repository is in the requests or the message of another | ARCH-PROJECT-ISOLATION |
| No key and no pass is in a log, a message or a run record | ARCH-KEYS-SPLIT |
| No run spends more than its limit | REVIEW-LIMITS |
| No pass stays open after its run | ARCH-ROUND |
| Nothing was approved, blocked or merged | REVIEW-ADVISORY |

A new product adds its own rules. For sluice the first one is about money: what it counted equals what the fake model charged.

## 5. First scenarios

**Load.** The review has no address to send requests to: it looks for work by itself. So its load is set on the fakes.

- 100 pull requests appear at once, and the model needs 30 seconds for an answer. We look at how long the last one waits, and at memory.
- One repository gets 50 pushes in a minute. The others must not wait because of it.
- Six hours of ordinary work. Memory, open files and disk must not grow without end.

**Chaos.** One failure at a time:

- the service is killed in the middle of a review, and right after it wrote the message but before it recorded that;
- sluice is off for ten minutes, or Postgres under it is;
- the model stops in the middle of an answer;
- the code host answers 500, or "too many requests", exactly when the message is written;
- the disk is full when the run record is written;
- a new push arrives while the old review is being published.

**End-to-end.** One pull request from opening to the message, a second push, a pull request that switches the review off, and the harmful pull requests from step 6 of the [plan](review-plan.md).

The numbers are ours. The first run shows what is normal, and the limits are set after it.

## 6. What we take ready-made

Found on 2026-12-27 by a search; we have run none of them.

| For | Candidate | To check first |
|---|---|---|
| Starting containers from tests | [Testcontainers for Node.js](https://node.testcontainers.org/features/networking/) | How long a start takes in CI |
| Cutting and slowing connections | [Toxiproxy](https://github.com/Shopify/toxiproxy), license MIT, last change 2026-12-22. It has a [module for Testcontainers](https://node.testcontainers.org/modules/toxiproxy/) | Whether it can cut an answer in the middle |
| Fake GitHub | [vercel-labs/emulate](https://github.com/vercel-labs/emulate): keeps pull requests and comments between calls. License Apache-2.0, last change 2026-12-25 | Whether it serves commits over git; whether it can answer with errors on demand. If not, we write only the few calls we use |
| Load on sluice | [k6](https://grafana.com/docs/k6/latest/) | Answers that arrive in pieces need an [extension](https://github.com/phymbert/xk6-sse). Not needed for the review |

We write ourselves: the fake model, the scenarios and the rules. They are what is particular to us. For scale: the old vizzori's kit, with a fake sluice, databases and certificates, was about 1,070 lines.

## 7. Where it lives and what it touches

**A project of its own, with its own repository. Decided 2026-12-27,** recorded in [ADR 31](../architecture/adrs/0031-the-test-platform-is-a-project-of-its-own.md). We had proposed a folder in vizzori. The working name is `testbed`; it is written in TypeScript.

- It imports nothing from the products. The products use only its fakes, in tests, as an image or a command pinned by version.
- Inside, the engine (fakes, environment, faults, report) names no product. A suite holds the scenarios and rules of one product: `suites/vizzori`, `suites/sluice`.
- Whoever changes a product cannot change its end-to-end tests in the same PR.

**The stand in vizzori-infra stays what it is:** one long-lived place where people look at the product. The platform makes an environment for one run and throws it away. It never breaks things on the stand while people use it.

**The mini environment of our agents** (stage 3c) needs the same things: containers, mocks and faults inside a closed machine. A team brings its own tests, and can start from our engine.

## 8. When, and what is decided

| Piece | What is in it | Who uses it first |
|---|---|---|
| **1. Fake model** | The project itself: tests, CI, rules. A server that answers by a script, in one piece or as a stream, fails on demand and remembers every request | Step 1 of the [plan](review-plan.md): component tests of the command |
| **2. Environment, faults, rules** | One command starts images and removes them; faults; the check of rules; the report. Tried on sluice's admin calls and Postgres, because they work today | Step 5 of the plan |
| **3. Fake code host** | Pull requests, git, comments, errors on demand. The weekly comparison with the real GitHub | Step 4 of the plan |
| **4. The review's suite** | The chaos and load scenarios of section 5 | Step 5 of the plan: killed in the middle, five PRs at once, sluice off |
| **5. sluice's suite** | Its load and its rule about money | When sluice passes its gate |

**Decided 2026-12-27:**

1. A project of its own, not a folder in vizzori.
2. It is built in pieces, and each piece is used at once.
3. The author of a part is not the only one who writes its chaos tests. Until there is a second person, the owner reads the list of rules and scenarios.
4. A red night stops a release when a rule of section 4 is broken. When something only became slower, it is reported and a person decides.

**Open:** the final name, whether the repository is public, and who writes it.

## 9. What to trust with caution

- Only the first pieces exist: a scripted model, and checks of the review command from outside. No load test and no chaos test has been written or run.
- Load numbers from a laptop or from GitHub's shared machines vary a lot. They show a tenfold slowdown, not a ten percent one. Exact numbers need one machine of our own.
- A fake proves only that we handle what we thought of. The weekly comparison helps, but the real host and the real model will still surprise us.
