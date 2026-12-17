---
title: "Steward: learning infrastructure as code on a real problem"
summary: I started Steward to learn infrastructure as code, and picked a real problem in my own Azure subscription; the hardest part was not writing OpenTofu but deciding who owns each resource.
date: 2026-11-26
project: steward
topic: Azure
tags: [Infrastructure as code, OpenTofu, Azure, Platform design]
takeaways:
  - "Learn infrastructure as code on a problem you actually have: the hard part is deciding who owns each resource, not writing the code."
  - "Write the ownership boundary as a table, and make sure no resource is declared by two states."
  - "Keep whatever stores the state outside the state it stores, and outside anything a destroy can reach."
  - "Make cost a design input: deploy what has no fixed cost, and switch the rest on when a consumer needs it."
draft: false
---

## The problem

I wanted to learn infrastructure as code (IaC) properly: describing cloud resources in versioned files and letting a tool create and change them, instead of clicking through a portal. A tutorial would have taught me the syntax. I wanted a problem with real constraints, and I had one in my own Azure subscription.

[Arcana](/notes/arcana-rag-pieces/), my rules assistant, was the first project deployed there. Its OpenTofu code created everything it needed, including the expensive pieces: the PostgreSQL server, the Container Apps environment that runs its containers, the container registry, the log workspace and the AI models. Archivist, a second project, then reused those resources by looking them up from its own code. It worked, but the most expensive resources in the subscription belonged to one application’s state, and Archivist’s own decision records already asked to reconsider the arrangement when a third project appeared. Herald, the third project, was on its way.

So [Steward](https://github.com/juliofuentescerrada/steward) became my learning project: a separate repository that owns the shared Azure resources, while each application keeps its own infrastructure in its own repository.

## What I tried

The first deliverable was not code. It was an inventory of what already existed in Azure, compared with Arcana’s code, and a set of decisions written as architecture decision records (ADRs) before anything was created. My first idea of the subscription’s layout repeated my name, a project code and a region code in every resource name. I rejected it as redundant, and the structure ended up small:

```text
subscription
├── rg-management   state of the infrastructure and pipeline identities
├── rg-shared       common runtime resources
├── rg-identity     shared sign-in directory, managed by hand
└── rg-<app>        one resource group per application, owned by its repository
```

The work then went in milestones, each delivered as reviewed pull requests: inventory and decisions, bootstrap and delivery, the shared platform, and Arcana moved onto it. Archivist and Herald followed as new consumers.

## What worked

**An ownership boundary written as a table.** The most useful document in the repository is a table with two columns: what Steward owns and what each application owns. Steward owns the PostgreSQL server, the Container Apps environment, the registry, the log workspace and the AI account. Each application owns its database, its container apps, its images, its secrets and its own state.

The table forced decisions that a diagram would have hidden. A database belongs to its application, but creating one needs permissions over the whole server. The answer was to split the moment from the owner: an operator creates the database during onboarding, and the application imports it into its own state. No resource is ever declared by two states.

Applications find the shared resources by name, through the provider’s `data` sources, not by reading Steward’s state. The names are a documented contract: changing one means coordinated pull requests in every consumer.

**State that does not depend on itself.** OpenTofu keeps a state file that records what it manages, and that file has to live somewhere. If the code that creates the storage also stores its own state there, a mistake can delete the thing that remembers what exists. Steward creates its management resources with a short Azure CLI script that has no OpenTofu state at all: a versioned manifest lists what it owns, and running it again reconciles only those resources and refuses to adopt anything else that happens to share a name. The platform’s state lives in that storage, out of reach of a `destroy` of the platform.

**Privileged steps kept out of the pipelines.** No pipeline is an owner of the subscription or an administrator of the database server. Onboarding a consumer is a privileged step run by me as the operator: it creates the application’s delivery identity, a container for its state and the grants it needs on the shared resources. The application’s pipeline can then assign roles to its own runtime identities, but only through a delegation with a condition that limits it to three roles (pulling images, calling the models and reading secrets) and to service identities. It can never hand out an administration role.

**Cost as a design input.** I set a target of 30 EUR a month for the whole subscription. Resources with no fixed cost, such as the log workspace and the Container Apps environment, are always deployed. The ones with a fixed cost, such as PostgreSQL, the registry and the model deployments, sit behind reviewed switches and are turned on in a pull request that states the need and the cost. Service Bus, the message broker Herald had chosen, stays off until Herald actually needs it. Once active, the platform’s fixed cost came to about 20 EUR a month.

## The trade-off

This design costs manual work. Every onboarding has privileged steps that I run by hand and record as evidence. An automated onboarding service would remove them, but it would add components and cost that three personal projects do not justify.

It also keeps the network simple. The services use public endpoints with authentication through Microsoft Entra ID, Microsoft’s identity service, without a private network, private endpoints or a firewall. That keeps the cost down for a proof of concept, but separate resource groups are not network isolation, and the decision records say so rather than pretending otherwise.

Moving Arcana had a cost too. Container apps cannot be moved between environments, so Arcana was recreated from scratch on the shared platform, and its old resources were removed before the new ones were turned on. That avoided paying for both at once, but Arcana was down in between and lost its stored conversations.

## What I would change

- **Keep identifiers out of Git from the first commit.** The subscription and tenant IDs were in a configuration file and in evidence documents. They are not credentials, but they identify a personal account, and the repository was going to be public. I moved them to environment variables later; the old commits still contain them, because rewriting public history was out of proportion for identifiers that grant no access.
- **Design onboarding with two consumers in mind.** The database role model was designed around Arcana: a migration role plus read-write and read-only runtime roles. Archivist uses a single identity and rebuilds its own schemas on every run, so the model had to change to optional roles and permission to create schemas in its own database.
- **Question a security split before building it.** I planned separate identities for planning and applying changes. While implementing it, the coding agent I worked with showed that it isolated nothing: both identities had to trust the same GitHub branch, and the planning one also needed write access to the state for locking. One identity with narrow permissions and the controls OpenTofu and GitHub already offer replaced it.
