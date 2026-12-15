---
title: "Herald: a tournament manager with no game in its core"
summary: Herald keeps game rules out of its core and its modules apart inside one deployable; in its first milestone, “no game in the core” turned out to be a boundary checked on every commit more than a plug-in system.
date: 2026-12-10
project: herald
topic: Architecture
tags: [Modular monolith, DDD, CQRS, Wolverine, .NET]
takeaways:
  - "Choose a domain for a reference project by its rules, not its novelty: one you already know lets the effort go into the design."
  - "A modular monolith keeps one deployable and one database, but its boundaries hold only if tests and scripts check them."
  - "Save a change and the message about it in one transaction, and make consumers safe to receive it twice."
  - "Run a spike before trusting a framework with your design: it can change the decision you wrote down."
draft: true
---

## The problem

Herald runs tournaments: it takes entries, prepares pairings, records results and publishes standings. I started it on 6 November 2026 as a reference project, a small system that shows end to end how I build with .NET and Azure.

A reference project needs a domain small enough to finish and rich enough to justify its architecture. Tournaments have what I was looking for:

- rules that a form validation cannot express, such as capacity, readiness and what a valid result is;
- more than one area with its own language: organisations, tournaments, registration, competition, standings;
- processes that last weeks, from registration to the final table;
- reads that look nothing like writes: a result changes one match, a table reads all of them.

I also know the domain well, so the effort could go into the design rather than into learning the rules.

One risk came with it. A tournament for a card game, chess or padel differs in details (draws, points, tiebreakers, best of three) but not in shape. If Herald were built around one game, that game’s rules would leak everywhere.

## What I tried

I wrote the main decisions as architecture decision records (ADRs) before writing code: the first twelve are in the repository’s first commit.

**No game in the core.** A game’s rules are meant to enter as a **policy**, chosen when a tournament is created: whether draws exist, points per result, tiebreakers, single games or best of three. A game’s data enters through an adapter.

**A modular monolith.** Herald is one deployable application split into modules, one per area of the domain:

| Module | Owns |
| --- | --- |
| Organisations | Organisations, their members and permissions |
| Tournaments | Configuration, publication and lifecycle |
| Registration | Entries, capacity, waiting list and check-in |
| Competition | Rounds, matches, results |
| Standings | Tables and their explanation |

Modules never reference each other. Each one owns its own schema in a shared PostgreSQL database, and there are no joins across schemas. Inside a module, the domain model sits at the centre and each use case is a **vertical slice**: one folder with its request, validation, handler and response, which never depends on another slice.

**Commands and queries apart (CQRS).** A command changes state through the domain model and its rules. A query never loads that model; it reads straight into the shape the screen needs. Both run through Wolverine, a .NET library that handles commands, events and HTTP endpoints. I chose it partly for its licence: MediatR, the usual choice for in-process commands, became dual-licensed with a commercial option, and it would not have covered messaging anyway.

**Rules in the domain, state in tables.** Aggregates, the objects that guard each group of rules, raise domain events when something changes. The current state is stored with EF Core. Event sourcing, rebuilding state from a log of events, fits tournaments well, but it would have changed how every part is written, and it stays a candidate for later.

## What worked

**Boundaries that are checked, not remembered.** Architecture tests fail if the domain depends on infrastructure, if one slice uses another, or if one module references another. A rules script rejects game names in code. It runs after each edit the coding agent makes, before each commit and in continuous integration, so “no game in the core” is not a convention I have to remember.

**Saving and announcing as one step.** When an operator records a result, Competition saves the match and Standings has to hear about it. Saving and then publishing can lose the message if the process fails in between; publishing and then saving can announce a result that never happened. Herald uses a **transactional outbox**: the outgoing message is stored in the same transaction as the match and sent after the commit. On the other side, an **inbox** records each message before handling it, so a repeated delivery is not applied twice.

The consumers do not rely on the inbox alone. An event that describes state carries the whole state and its revision number, and a consumer keeps the highest revision it has seen. Duplicates, reordering and late deliveries leave the same result.

**A spike that changed a decision.** The design I wanted gave each module its own message store in its own schema. A short spike, a throwaway experiment, showed that the Wolverine version I used mapped every module’s messages to one schema, leaving them in the wrong module’s store, where they would be redelivered on restart or never marked as handled. I switched to one shared message store and recorded why, together with the condition for revisiting it.

**Where it stands.** Herald’s first product milestone, an organiser running a round-robin league for individuals or teams through web and API, had its last slice archived on 22 November. Its cloud milestone, completed on 9 December, deploys Herald to Azure on every merge, on the [shared platform I built in Steward](/notes/steward-learning-iac-on-a-real-problem/). The next milestone, a portal for participants, has started.

## The trade-off

In its first milestone, “no game in the core” is mostly a rule about what the core may not contain. Standings use one built-in scoring rule: three points for a win, one for a draw, and positions shared on equal points. Configurable tiebreakers and result profiles are planned for later milestones. The boundary leaves room for them, but no second game has tested it yet.

A modular monolith also keeps some coupling. Modules share one process, one database and one message store, so a failure in one affects all of them. Each module’s copy of another module’s facts is updated a moment later, so a module has to detect and report changes that crossed. And the decision records are honest about what is still open: several are “Proposed”, and they are accepted only when the work that settles them is done.

## What I would change

- **Prove the policy seam earlier.** A second scoring rule, even one used only in tests, would show that the core really is game-agnostic instead of leaving it as a promise.
- **Run the spike before writing the ADR.** The message store decision was written first and corrected after the spike. For a decision that depends on how a framework behaves, the experiment should come first.
