---
layout: post
title: "Managing Enterprise Codebases in the Age of Software Factories"
excerpt: Preparing complete, version-pinned workspaces for coding agents
author: haandol
email: ldg55d@gmail.com
tags: software-factory codebase multi-repo coding-agent ddd microservices ontology
publish: true
published: true
date: 2026-11-25 19:01:31 +0900
last_modified_at: 2026-11-29 10:33:52 +0900
lang: en
translation_key: enterprise-codebase-management
korean_url: /2026/11/25/enterprise-codebase-management.html
permalink: /en/2026/11/25/enterprise-codebase-management.html
---

## TL;DR

- Sync the required code and contracts to pinned versions before handing work to the agent.
- Make and verify routine changes in the prepared local workspace.
- Use company-wide search for examples, contract changes, and incident investigations.

## Introduction

Suppose an agent working on refund notifications opens the payments repository and fetches the latest client code every time it gets a task. Check out yesterday’s order commit again today and the agent can end up reading different code simply because payments has shipped a new release. **The version the agent builds against should be settled before it starts the task.**

My team at Amazon keeps several components in one repository, while the services we depend on change independently in other teams’ repositories. In [The Two Sides of AX, Part 2](/en/2026/11/17/software-factory-team-tooling-runbook.html), I described how a team prepares its code and tests and starts delegating work it can verify. Here the question is how a team with dependencies across repositories can give an agent **a local workspace that already contains the code it needs**.

Delivering that code fast enough also matters in a software factory. Anthropic reported that merges into its monorepo rose from about 2,500 changes a day on average in May 2026 to more than 30,000 a day by September. CI alone was checking out code around 25 million times a day. Anthropic built its own version control system and migrated the monorepo from Git to Scion in five months to handle the load.[^1] When teams release independently, they also have to decide which revisions go into a given workspace.

## 0. Prepare the workspace before handing it to the agent

In domain-driven design (DDD), a bounded context (BC) is the scope within which a business model and its terms have consistent meanings. As long as the behavior promised across that boundary holds, a provider can change and deploy its implementation independently.[^2] I think the same principle applies to the development environment. **Once a snapshot of the BC has been checked out and prepared, its code, team conventions, adopted external contracts, and tests should be sufficient to explain and verify a routine change.** This holds whether a repository contains several contexts or a context draws code from several packages.

Suppose the orders service sends refund notifications. If it calls a shared library to calculate amounts, the agent needs to be able to read and build against the library version the orders team adopted. Chromium does something similar. It records the V8 revision that goes with its browser code and fetches that source when a developer prepares a workspace.[^19]

What does orders need from the payments service it calls over the network? To send the notification, the team needs to know **when it can tell a customer that the refund is complete**. Suppose payments publishes a v1 specification promising to emit the event once the money has been returned, along with a sample message. Orders can commit a copy alongside its code and install the matching client.[^16]

{% raw %}
```mermaid
flowchart TD
    O["Orders repository<br/>Notification code, v1 contract, tests"] --> W["Orders team’s local workspace"]
    V["Versions pinned by orders<br/>Payments client and shared library"] -->|Sync during setup| W
    W --> A["Agent edits notification"] --> T["Build and test locally"]
```
{% endraw %}

Once setup is complete, turn off company-wide search and ask the agent to show the refunded amount in the customer notification. It should be able to find the `amount` field of the `RefundCompleted` event in its local v1 specification, edit the order code, and use the sample message from payments to test that the customer sees the right amount. An integration test checks whether the deployed services keep that promise together.

## 1. Spotify finds consumers across the company and proposes changes in their repositories

In a migration Spotify described in 2026, new versions of two user datasets affected about 1,800 pipelines that read the old datasets directly. The data team used Backstage, Spotify's internal developer portal, to identify downstream consumers, then searched the code to select the repositories to change.[^3]

Finding those repositories didn't tell Honk, Spotify's coding agent, how to edit them. When the team adapted a migration guide written for engineers, Honk sometimes guessed incorrectly which field in the new dataset corresponded to one in the old. The team supplied a table of field mappings. Where a change called for a decision by the consuming team, Honk left the field alone and added a comment pointing the reviewer to the guide.[^3]

Spotify opened 240 automated pull requests (PRs) for its SQL-based pipelines. The team left Scala-based pipelines out of the automated rollout because implementations varied considerably between repositories. Company-wide search answered **where to make the changes**. The data team's field mappings supplied the information the agent needed to implement them in each repository.[^3]

## 2. How we find a service at Amazon and choose a version

In a microservices architecture, a team owns a service and other teams use it through a published interface. That lets the service team change its implementation without coordinating a deployment with every consumer.[^4]

In my work at Amazon, that division of responsibility carries over to the repositories. The team providing a service versions the code and contracts it shares, and my team's repository records the dependency version we've adopted. When the provider ships a new release, we can keep developing against the existing contract for as long as it's supported.

At Amazon I use MCP (Model Context Protocol) tools to search internal code and unstructured documents such as wiki pages. The internal code search service offers both text matching and semantic search using embeddings of the code itself. An agent might start by searching the docs for “refund complete” and learn the name the payments team uses for the event. Searching the code for that name can lead it to the event definition and to tests in services that already handle it. The agent can start without knowing a repository or function name.

I think of this as **discover globally, understand locally**. If our test guide already explains how to wait for asynchronous work, the agent can use it directly. When we need a new pattern, we can look at examples from other teams. Once we adopt one, it belongs in our guide or linter so the next task can use it too.

Google reports that about a third of its human developers’ code searches were for examples of how others had done something. It also explains why a production investigation needs code from the time of the incident.[^17] I want that kind of search to be easy to reach in a software factory. If routine edits to the same feature repeatedly require another team’s source, first check for dependency code or contracts missing from the workspace.

### What the agent can read in its workspace

An OpenAI team building a product with Codex also keeps the material its agent needs in the repository. A short `AGENTS.md` points to the relevant documents. Design decisions, database schemas, and reference material for external tools are versioned alongside the code. When a decision made in chat affects implementation, the team brings it into the repository. An agent opening that revision can read the decision and the code it applies to together.[^7]

The Claude Code team describes a deliberate choice to let the agent **find its own context**. An early internal version indexed the codebase in a vector database and handed Claude relevant snippets before each response. Giving Claude a `Grep` tool let it choose what to search for and read the matching files to gather the context it needed.[^9]

OpenAI’s *Codex Prompting Guide* recommends `rg` (ripgrep) for text searches and `rg --files` for listing files.[^14] An agent working on orders could read an event name in the local payments specification, then use it to find the notification code and tests.

Cursor also says it stopped precomputing codebase embeddings for agent search as models got better at finding code with grep.[^8] Its Instant Grep tool uses a local text index to cut the wait for repeated searches in a large repository. An agent can find a test it just edited, even before committing it.[^18]

## 3. Five principles for applying microservice design across repositories

For the orders team, a completed cancellation might mean an item will no longer ship. For the payments team, a refund is complete once the money has been returned to the customer. In DDD, the scope within which terms and rules have consistent meanings is a *bounded context*. When two such models exchange information, their teams can document a shared language for that exchange. DDD calls this pattern *Published Language*.[^2][^10]

A specification that says which event means “refund complete” serves that purpose for these teams. Payments can split an internal state into several finer-grained ones. As long as the event still means what its contract promises, the notification code in the order service keeps working.

Microservices work together through APIs. The knowledge agents need when they work across repositories can follow the same boundaries. For orders and payments, that gives us five principles.

1. **Each bounded context owns its domain knowledge.** The orders team defines and maintains the rules for when an order is canceled. The payments team defines what makes a refund complete.
2. **Developers should be able to understand and change a service in its own repository.** With the right version of the payments contract installed, an orders developer can change and test the notification rules without setting up the payments team's development environment.
3. **Expose only what other repositories need, through an explicit interface.** Payments documents the meaning of refund statuses and events in its API specification. Its team can change the internal database tables independently.
4. **The central catalog records where knowledge lives, who owns it, and how services relate.** Making catalog entries searchable with the same tool lets an agent look up refunds, locate the specification owned by payments, and identify orders as a consumer. Payments maintains the definitions of the refund statuses in the original specification.
5. **Sync the required versions during workspace setup.** Orders pins its client and shared libraries in its lockfile. It pins a commit for any specification or source that isn't packaged. The agent reads those prepared files locally.

### What changes for orders on the day payments releases v2?

When I started designing CodeGrep, a company-wide code search tool inspired by this article, the question I kept coming back to was **when another team actually needs to get involved**. If payments moves an internal file and the refund event keeps its meaning and format, orders can carry on. If payments renames the refund amount field from `amount` to `refundedAmount`, services that read the old name will no longer find the amount in the new message.

Before announcing the change, payments has two questions. Which repositories declare that they use the v1 contract? Where does the code actually read the `RefundCompleted` event? Suppose only orders shows up in the declarations, but the returns service also shows up in the code search. Payments can now check with returns about whether it uses that field.

{% raw %}
```mermaid
sequenceDiagram
    participant P as Payments
    participant O as Orders
    Note over P,O: Orders uses the v1 payments contract
    P->>P: Search across teams for affected consumers
    P->>O: Publish v2, field changes and v1 support dates
    Note over O: Test today’s notification edit locally on v1
    O->>O: Update code and tests with the v2 spec and sample
```
{% endraw %}

As long as payments supports v1, orders can choose when to move. If today’s task is to change the wording of the notification, the agent tests against the v1 sample already in the repository. When orders is ready to switch, it checks that the target environment supports v2 and updates the contract alongside the code that uses it. A developer can then return to either orders commit and rerun its tests with the field name that applied at the time.

## 4. Model business processes in the language of the people who run them

The payments specification tells you how to request a refund. Who decides whether it's acceptable to return the money before the item has been collected? Finding a code path that issues a refund before collection doesn't tell you whether the business approved an exception or someone missed the collection check.

That's why I think a rule that spans several steps, such as advance refund approval, is worth agreeing on with the people who run the process. An ontology is a model of business concepts and their relationships. If the returns team calls the decision “advance refund approval,” the model can use that name and record who makes the decision and what it permits. With DDD's **ubiquitous language**, an agent can search for the exact words in the requirement and read the rule. I see no need to embed a model that already distinguishes an advance refund request from its approval.

### Three layers from business process to code

In the knowledge structure I use, the business process sits at the top, expressed as an ontology. One layer down, an architecture decision record (ADR) describes the design chosen to uphold a business rule, the reason for that choice, and the behavior the feature must guarantee. At the bottom, code implements that behavior and tests check it.

![The ontology requires the returns team to approve refunds before collection. The ADR requires approval for the specific return, and a test checks that payments receives no call without that approval.](/assets/img/2026/1125/knowledge-layers-en.svg){: .diagram-image }

For example, an approval for a different return must never authorize a refund before collection. Once that condition is in an ADR, the same test can check it after a change to the library that looks up approvals. If the returns team decides to end advance refunds altogether, the change starts with the business rule in the ontology and carries through to the affected ADRs and code.

### Sharing the business model and choosing the level of detail

The returns team can version its business ontology in a Turtle file (`.ttl`) in its own repository. That format is enough to express the business concepts and their relationships as text.[^11]

Even if several teams keep their ontologies in a shared company repository, **the returns team still sets the conditions for advance refunds and approves changes to that rule**. A team adopting the rule can look up the original at first integration or when the rule changes. For routine work it uses the revision recorded in its own repository.

When processes get complex, I find it useful to borrow the C4 model's idea of **viewing the same subject at different levels of zoom**. Just as C4 moves from a whole system to its components, a business overview can show where returns, logistics, and payments hand work to one another. Someone changing advance refunds can then zoom into the returns process to see who approves one and when it can be issued before collection. Both views belong to the top layer, the business ontology.[^12]

I built `ontology-writer` and `adr-writer` around this structure. When the returns team changes its advance refund rule, the ontology points to the relevant ADR. The team can follow that decision through to the code and tests that check it.[^13]

## 5. Company-wide search for questions the workspace cannot settle

Suppose orders wants to test its rule that a customer gets one notification even if the refund event arrives twice. The local tests have no example of delivering the same message twice. This is a good time to ask the agent, “How do other teams test for duplicate notifications?” The part worth borrowing is how another team reproduces duplicate delivery. The orders team’s own rule determines how many notifications its test should expect.

### Using OpenSearch to find examples and investigate an incident

Scanning all the source on every query comes at a cost. GitHub measured how quickly ripgrep could scan a file held in memory. At that rate it estimated that scanning the 115 TB in its search corpus would occupy 2,048 cores for about 96 seconds. GitHub’s code search uses a text index to narrow the candidate files before checking their contents.[^15]

In the design I propose, the agent can call an MCP tool to search company code and documents through OpenSearch when it needs to. A keyword search works for a known event or field. When the function name is unknown, a description such as “notify once when the same event arrives twice” can turn up similar functions. The results point to source the team can read and identify its revision.[^5]

{% raw %}
```mermaid
flowchart TD
    Q["Agent requests company-wide search via MCP"] --> K["OpenSearch keyword search<br/>Example: RefundCompleted"]
    Q --> S["OpenSearch similarity search<br/>Example: suppress duplicate notifications"]
    K --> R["Check accessible source and revision"]
    S --> R
    R --> E["See how another team’s test<br/>reproduces duplicate delivery"]
    R --> D["Compare the deployed code<br/>with its contract during an incident"]
```
{% endraw %}

Another team’s recent code will often do for a test example. If a customer received two notifications last night, a fix might already be in the code that turns up today. The agent needs the commit from last night’s deployment record. If search doesn't cover that revision, the tool should say so, and the agent can open that commit directly.

If a file has moved and search still points to its old path, the agent might conclude the file is gone. In CodeGrep I plan to prioritize updates to the text index and show how recent the results are. The service also needs to check access when it returns a result. A team that lost access today should no longer see code it could read yesterday.

Embedding functions means paying to update the affected vectors as the code changes. When commits are coming in quickly, I’d base that investment on how often similarity search finds the right function on real queries where keyword search falls short. [Proposed MCP tool specification](/assets/specs/enterprise-code-search-mcp.json)

## Closing thoughts

My first question about a software factory is **whether rebuilding a workspace from the same commit gives the agent the same code to build and the same tests to run**. If orders has pinned payments v1, tomorrow’s order build should still use v1 even if payments ships v2 today.

Routine development should finish in that prepared workspace. When a team needs to compare conventions, adopt a new contract, or investigate the implementation that was running during an incident, make the source easy to reach through company-wide search. If every task starts with an external lookup, check which code the workspace is missing.

[^1]: Anthropic, [Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control).
[^2]: Microsoft Azure Architecture Center, [Use domain analysis to model microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis).
[^3]: Spotify Engineering, [Background Coding Agents: Supercharging Downstream Consumer Dataset Migrations](https://engineering.atspotify.com/2026/4/background-coding-agents-dataset-migrations-honk-part-4).
[^4]: AWS, [Microservices, independent deployment, and APIs](https://aws.amazon.com/microservices/) and [service ownership on Amazon teams](https://aws.amazon.com/executive-insights/content/amazon-two-pizza-team/).
[^5]: MCP, [Tool calls](https://modelcontextprotocol.io/specification/2025-11-25/server/tools). OpenSearch, [full-text queries](https://docs.opensearch.org/latest/query-dsl/full-text/index/), [nearest-neighbor search](https://docs.opensearch.org/latest/query-dsl/specialized/k-nn/index/), [bulk writes](https://docs.opensearch.org/latest/api-reference/document-apis/bulk/), and [when writes become searchable](https://docs.opensearch.org/latest/api-reference/index-apis/refresh/).
[^7]: OpenAI, [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/).
[^8]: [The Cursor team's explanation of the change](https://forum.cursor.com/t/codebase-indexing-not-working-in-v-3-12-onwards/167527/7) and [Cursor's current search documentation](https://cursor.com/docs/agent/tools/search).
[^9]: Anthropic, [Seeing like an agent: how we design tools in Claude Code](https://claude.dev/blog/seeing-like-an-agent/), “Designing a search interface”.
[^10]: [Adopting agentic engineering in a development team](/en/2026/11/17/software-factory-team-tooling-runbook.html).
[^11]: W3C, [RDF 1.1 Turtle](https://www.w3.org/TR/turtle/).
[^12]: [My C4 model walkthrough (in Korean)](/2022/12/17/demystifying-c4model.html) and Simon Brown, [Diagrams and levels of zoom in the C4 model](https://c4model.com/diagrams).
[^13]: My [ontology-writer](https://github.com/haandol/alps-writer-plugins/blob/757049099990adfb4418238711d22dbe19bcbf22/plugins/ontology-writer/README.md) and [adr-writer](https://github.com/haandol/alps-writer-plugins/blob/757049099990adfb4418238711d22dbe19bcbf22/plugins/adr-writer/README.md) plugins.
[^14]: OpenAI, [Codex Prompting Guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide), “Recommended Starter Prompt” and “Other Custom Tools”.

[^15]: Timothy Clem, [The technology behind GitHub’s new code search](https://github.blog/engineering/architecture-optimization/the-technology-behind-githubs-new-code-search/), GitHub Engineering (2023).
[^16]: Pact, [Contract testing for consumer and provider interactions](https://docs.pact.io/).
[^17]: Google, [Software Engineering at Google, Code Search](https://abseil.io/resources/swe-book/html/ch17.html).
[^18]: Cursor, [Fast regex search: indexing text for agent tools](https://cursor.com/blog/fast-regex-search).
[^19]: Chromium, [Managing Chromium dependencies](https://chromium.googlesource.com/chromium/src/+/main/docs/dependencies.md).
