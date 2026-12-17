---
title: "Herald: one deployable, five modules, and the checks that keep them apart"
summary: Herald runs as a single application split into modules; what keeps it modular is not the folder structure but tests that fail on a crossed boundary and messages that commit with the data they describe.
date: 2026-12-10
project: herald
topic: Architecture
tags: [Modular monolith, DDD, CQRS, Wolverine, .NET]
takeaways:
  - "A modular monolith gives one deployable and one database; its boundaries hold only if tests check them."
  - "Save a change and the message about it in one transaction, and make consumers safe to receive it twice."
  - "Run a spike before trusting a framework with your design: it can change the decision you wrote down."
  - "Choose how messages travel with your tests in mind: routing that tests cannot run is routing nobody checks."
draft: false
---

## The problem

Herald runs tournaments: it takes entries, prepares pairings, records results and publishes standings. I started it on 6 November 2026 as a reference project, a small system that shows end to end how I build with .NET and Azure.

Tournaments suit that purpose because they have real structure:

- rules that a form validation cannot express, such as capacity, readiness and what a valid result is;
- several areas with their own language: organisations, tournaments, registration, competition, standings;
- processes that last weeks, from registration to the final table;
- reads that look nothing like writes: a result changes one match, a table reads all of them.

That structure asks for separation. But Herald has one maintainer and a small budget. Separate services would mean separate deployments, databases and network calls for a project that does not need them. A single application, on the other hand, tends to blur its boundaries until every part depends on every other. And the boundaries would move: the first map of the domain was explicitly a starting point, not a final design.

## What I tried

I wrote the main decisions as architecture decision records (ADRs) before writing code: the first twelve are in the repository’s first commit. The core is also game-agnostic: rules that differ between a card game, chess or padel are meant to enter as configuration, not code. But the decision that shapes everything else is how the application is split.

**A modular monolith.** Herald is one deployable application split into modules, one per area of the domain:

| Module | Owns |
| --- | --- |
| Organisations | Organisations, their members and permissions |
| Tournaments | Configuration, publication and lifecycle |
| Registration | Entries, capacity, waiting list and check-in |
| Competition | Rounds, matches, results |
| Standings | Tables and their explanation |

Modules never reference each other. Each one owns its own schema in a shared PostgreSQL database, and there are no joins across schemas. They talk only through integration events, versioned messages kept in a separate contracts project.

**Vertical slices inside each module.** The domain model sits at the centre, and each use case is a slice around it: one folder with its request, validation, handler and response. A slice never depends on another, and there are no global layers of “services” or “repositories” that would scatter one use case across the codebase.

**Commands and queries apart (CQRS).** A command changes state through the domain model and its rules. A query never loads that model; it reads straight into the shape the screen needs. Both run through Wolverine, a .NET library that handles commands, events and HTTP endpoints. I chose it partly for its licence: MediatR, the usual choice for in-process commands, became dual-licensed with a commercial option, and it would not have covered messaging anyway.

**Rules in the domain, state in tables.** Aggregates, the objects that guard each group of rules, raise domain events when something changes. The current state is stored with EF Core. Event sourcing, rebuilding state from a log of events, fits tournaments well, but it would have changed how every part is written, and it stays a candidate for later.

## What worked

**Boundaries that are checked, not remembered.** Architecture tests fail if the domain depends on infrastructure, if one slice uses another, or if one module references another. They run in continuous integration, so a crossed boundary is a failed check, not a comment in a review.

**Saving and announcing as one step.** When an operator records a result, Competition saves the match and Standings has to hear about it. Saving and then publishing can lose the message if the process fails in between; publishing and then saving can announce a result that never happened. Herald uses a **transactional outbox**: the outgoing message is stored in the same transaction as the match and sent after the commit. On the other side, an **inbox** records each message before handling it, so a repeated delivery is not applied twice.

The consumers do not rely on the inbox alone. An event that describes state carries the whole state and its revision number, and a consumer keeps the highest revision it has seen. Duplicates, reordering and late deliveries leave the same result.

**A spike that changed a decision.** The design I wanted gave each module its own message store in its own schema. A short spike, a throwaway experiment, showed that the Wolverine version I used mapped every module’s messages to one schema, leaving them in the wrong module’s store, where they would be redelivered on restart or never marked as handled. I switched to one shared message store and recorded why, together with the condition for revisiting it.

**Messages that stay in the process while the modules do.** The plan was to carry every integration event through Azure Service Bus, a message broker. When the first events between modules arrived, every module still ran in one process, and the local Service Bus emulator needed a SQL Server container that did not fit the tests’ Docker budget. The events now travel through durable local queues inside the application, with the same outbox and inbox guarantees. Handlers and contracts do not depend on the transport: when a module leaves the process, only the routing changes.

**Where it stands.** Herald’s first product milestone, an organiser running a round-robin league for individuals or teams through web and API, had its last slice archived on 22 November. Its cloud milestone, completed on 9 December, deploys Herald to Azure on every merge, on the [shared platform I built in Steward](/notes/steward-learning-iac-on-a-real-problem/). The next milestone, a portal for participants, has started.

## The trade-off

A modular monolith keeps some coupling by design. Modules share one process, so a failure in one affects all of them, and they deploy together. They share one database and one message store, so moving a boundary after data exists means migrating data between schemas.

Each module’s copy of another module’s facts is also updated a moment later, not in the same transaction. A module has to detect and report changes that crossed. If an organiser lowers a tournament’s capacity while Registration is admitting entries under the old one, Registration does not undo anything: it reports more admitted entries than places, and the organiser resolves it with the usual actions.

Local queues have a cost too: the Service Bus routing is not exercised by any automated test until a module leaves the process. And the decision records are honest about what is still open: several are “Proposed”, accepted only when the work that settles them is done.

## What I would change

- **Run the spike before writing the ADR.** The message store decision was written first and corrected after the spike. For a decision that depends on how a framework behaves, the experiment should come first.
- **Choose the transport with the tests in mind.** The first decision sent every event through Service Bus without asking whether the tests could run it. Asking that question on day one would have put local queues on the table from the start.
