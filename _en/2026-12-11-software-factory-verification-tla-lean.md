---
layout: post
title: "Verifying a Software Factory with TLA+ and Lean"
excerpt: Checking event order and credit arithmetic in an agent-driven development loop
author: haandol
email: ldg55d@gmail.com
tags: software-factory formal-verification tla-plus lean model-checking coding-agent
publish: true
published: true
date: 2026-12-11 14:17:10 +0900
last_modified_at: 2026-12-11 14:17:10 +0900
lang: en
translation_key: software-factory-verification-tla-lean
korean_url: /2026/12/11/software-factory-verification-tla-lean.html
permalink: /en/2026/12/11/software-factory-verification-tla-lean.html
---

## TL;DR

- TLA+ can reveal the sequence of events that breaks a rule.
- Lean can check a proof that a function delivers the promised result under stated conditions.
- A rule checked in a model still needs to be compared with the code the service runs.

## Introduction

Boris Cherny, the creator of Claude Code at Anthropic, asked Claude to use Lean to verify the Claude Agent SDK, a toolkit developers use to build agents. He reported that a few short prompts produced 16 proposed code changes, or pull requests, to fix bugs, including some that appeared when operations overlapped.[^1]

Lauren Tan, who works on Grok Bot at SpaceXSI, described how her team chose a tool for each problem. They used **TLA+** to check how notifications travel across devices and platforms. They also tried **Lean** on an algorithm that decides which items to draw as someone scrolls. Here they wanted to know whether the algorithm could make the content flicker or jump.[^2]

Amazon's **Project Code Confidence (C2)** gives developers a way to see a suspected bug in the code they actually run. An agent reads the code and its documentation to work out what the program should do. Mathematical tools such as Lean help check whether that account holds as operations occur in different orders. A mismatch could mean the agent misunderstood the intent. When C2 reports a bug, it supplies a test that shows the behavior in the actual implementation.[^3]

I used to think of Lean as a tool mathematicians used to write and check proofs while working on Millennium Prize Problems like the Riemann hypothesis. Then Lean and TLA+ kept coming up in accounts of software factories where agents implement changes and check their work.[^4] The SDK and notification examples made it clear that teams were already using these tools to check how their own products behaved. I wrote this post to work through a small example with each tool and understand what it could actually check.

## 1. Why TLA+ and Lean are getting attention now

Writing down a precise rule for a program and checking that it holds is called **formal verification**. For example, the rule “at most one person can book this seat” must hold even when two people try to book the last seat at the same time.

One cost of verifying a design this way is keeping a description of it alongside the service code and updating it as the code changes. An agent can now draft that description. The developer can spend time on questions that affect the result, such as “Both customers could see the seat available. Does our design account for that?”

With Lean, an agent can take on the work of writing a proof. For Google DeepMind's AlphaProof Code, researchers and AI models formalized the properties that the Signal protocol's core cryptographic code needed to preserve. Experts reviewed each specification, agents wrote the proofs, and Lean checked that the reasoning had no missing steps.[^5]

{% raw %}
```mermaid
%%{init: {"flowchart": {"nodeSpacing": 20, "rankSpacing": 25, "padding": 8}, "theme": "base", "themeVariables": {"primaryColor": "#f0f6f8", "primaryTextColor": "#193745", "primaryBorderColor": "#73929c", "lineColor": "#496570", "edgeLabelBackground": "#ffffff"}}}%%
flowchart TB
    accTitle: Two questions for TLA+ and Lean
    accDescr: Check whether competing bookings can confirm the same seat with a model checker. Use Lean to check the proof that spending deducts exactly the cost when funds suffice.
    Q["What do we want to check?"]
    Q --> A["Can both book<br/>the same seat?"]
    Q --> B["With enough credit,<br/>is the charge exact?"]
    A --> T["TLA+ model checking<br/>Find a failing order"]
    B --> L["Lean proof checking<br/>Check the general proof"]
```
{% endraw %}

## 2. TLA+, a language for describing how a system behaves

In TLA+ you write down **how a system starts and how it can change in a single step**. That description is called a specification. For a cinema booking system, we can leave out the color of the screen and most details of the seating plan. A small model only needs the information that matters for checking double bookings.

Imagine pausing the booking system. A record of who has seen the seat available and who has received a confirmation gives us its **state** at that moment. When a customer checks a free seat, their name goes on the list of people who have seen it available. A rule describing what can change between one state and the next is an **action**. If checking and confirming are separate actions, another customer's check can fall between them.

**TLC** is a tool for checking such models. Give it a finite model with a fixed number of seats and customers, and it explores the states reachable from the initial state through the allowed actions. A rule that should hold in every reachable state is an **invariant**. If TLC reaches a state that breaks the invariant, it shows the sequence of actions that led there. That sequence is a **counterexample**.[^6]

### Booking the last seat with TLA+

I used one seat and two customers, A and B. At the start, nobody has seen the seat available and nobody has a confirmed booking. As bookings proceed, we want to know whether more than one name can end up on the confirmation list.

Call the set of people with a confirmation `confirmed` and use `Cardinality` to count its members. The invariant “at most one person can have this seat” takes one line.

```tla
SeatLimit == Cardinality(confirmed) <= 1
```

I ran TLC on a model that confirms a booking for anyone who has seen the seat available. These four steps broke the invariant.

{% raw %}
```mermaid
%%{init: {"sequence": {"width": 64, "height": 30, "actorMargin": 12, "diagramMarginX": 4, "diagramMarginY": 4, "mirrorActors": false}, "theme": "base", "themeVariables": {"actorBkg": "#edf5f7", "actorBorder": "#73929c", "actorTextColor": "#193745", "noteBkgColor": "#ffeddf", "noteBorderColor": "#a65c32", "noteTextColor": "#652f16"}}}%%
sequenceDiagram
    accTitle: How two customers get the last seat
    accDescr: A and B each see the seat available before either gets a confirmation. The booking system then confirms both.
    participant A as A
    participant S as Box office
    participant B as B
    A->>S: ① Sees free seat
    B->>S: ② Sees free seat
    S-->>A: ③ Confirmed
    S-->>B: ④ Confirmed
    Note over S: Both have the seat
```
{% endraw %}

B can reach step 4 on the strength of what they saw at step 2. I changed the model so that adding a person to the list of confirmed bookings requires the list to be empty **in that same action**. Once A has a booking, B no longer meets the condition. The invariant then held in every reachable state of the two-person, one-seat model. In a booking service, one way to implement that action is to have the database check availability and record the reservation in one operation.

## 3. Lean, a language for writing functions and proofs

Lean is a programming language in which you can write and run a function. It is also a **proof assistant** that can check a proof of a claim about that function. The statement you want to prove is called a **proposition**. A person or an agent writes the proposition and its proof. Lean checks that each step follows from the function's definition and facts already established.[^7]

Consider a function that adds one to a number and then subtracts one. Giving it 5 and getting 5 back tests that particular input. The claim we want to prove is that *any* natural number comes back unchanged. Call the input `n`. By the function's definition, its result is `(n + 1) - 1`. Subtracting the one we just added gives us `n`. Neither step depends on which number we started with, so the argument works for every natural number. Writing a proof in Lean means putting that argument in a form the computer can check.

### Proving a credit deduction in Lean

If the balance covers the cost, our credit function subtracts the cost. Otherwise it returns the original balance. Spending 3 credits out of 10 leaves 7. Trying to spend 3 out of 2 leaves 2.

The proposition we want to prove this time has a condition. **When the balance covers the cost**, the remaining balance plus the cost must equal the original balance. For our ten credits, that means `7 + 3 = 10`.

![Ten equal blocks before spending become seven remaining credits and three spent. Together they account for all ten.](/assets/img/2026/1211/credit-deduction-en.svg){: .diagram-image }

```lean
def spend (balance cost : Nat) : Nat :=
  if cost ≤ balance then balance - cost else balance

theorem spend_exact (balance cost : Nat) (h : cost ≤ balance) :
    spend balance cost + cost = balance := by
  simp [spend, h, Nat.sub_add_cancel h]
```

`Nat` is the type of nonnegative integers. We use `h` to name the assumption that the cost is at most the balance. On the last line, `simp` uses that assumption to select the first branch of the function. That leaves `(balance - cost) + cost = balance`, precisely the subtraction fact that Lean already knows as `Nat.sub_add_cancel`. Lean's proof checker, the kernel, checks the result. We can replace 10 and 3 with any natural numbers that satisfy the assumption and the conclusion still holds.

Suppose a faulty deduction function returns zero for every input. Spending 3 out of 10 should leave 7. Watch what happens when a test checks the same wrong return value against two different rules.

{% raw %}
```mermaid
%%{init: {"sequence": {"width": 90, "height": 32, "actorMargin": 18, "diagramMarginX": 5, "diagramMarginY": 5, "mirrorActors": false}, "theme": "base", "themeVariables": {"actorBkg": "#edf5f7", "actorBorder": "#73929c", "actorTextColor": "#193745", "signalColor": "#345563", "noteBkgColor": "#f5f8f9", "noteBorderColor": "#8ba2aa", "noteTextColor": "#193745"}}}%%
sequenceDiagram
    accTitle: A charge of 3 leaves a balance of zero
    accDescr: The test asks to spend 3 from 10. The faulty function returns zero. This passes the rule that spending never increases the balance and fails the rule that the balance plus cost must equal 10.
    participant T as Example test
    participant F as Faulty function
    T->>F: Spend 3 out of 10
    F-->>T: Return 0
    rect rgb(238, 246, 242)
        Note over T,F: Rule 1<br/>Balance never rises
        T->>T: 0 ≤ 10 · Pass
    end
    rect rgb(255, 242, 232)
        Note over T,F: Rule 2<br/>Deduct only the cost
        T->>T: 0 + 3 ≠ 10 · Fail
    end
```
{% endraw %}

Zero is at most 10, so the first rule misses the loss of the remaining 7 credits. For the second rule, this one input is a counterexample. Lean can prove the first property for a function that always returns zero. The equality in `spend_exact` cannot hold for that function.

## 4. Using the results in a software factory

Boris Cherny wrote, “I sometimes combine Lean and TLA+ to look for issues around data flow, concurrency, and state mgmt.” In other words, he looks at where data goes and how state changes when operations overlap.[^1] After her talk, Lauren Tan also argued that the term “software factory” was less useful than discussing specific checks a team could build into its own codebase.[^8]

For the booking feature, the team can keep “at most one person per seat” as a requirement in the repository. When TLC returns the four-step sequence above for a design an agent drafted, the agent can locate and fix the gap between reading the seat and confirming the booking. For a change to the credit calculation, a Lean proof serves a similar role. If the proof fails, the agent can investigate whether the function is wrong or the argument still needs a step.

These checks can run in continuous integration (CI) whenever someone submits a change. If the revised booking model allows a double booking, TLC shows the sequence that leads to it. If Lean cannot verify the proof for a revised credit function, the developer can see which claim still needs a proof. Each result is about the model or function submitted to the checker. A change to the service code alone can leave the model check passing.

The factory's release process can be checked too. Suppose version B is waiting to deploy when a delayed test result for version A arrives. Code that only looks for a passing result could release B before B has been checked. A TLA+ model can explore that ordering if we specify that **the version that passed must be the version being released**. We can then send the same sequence of results to the deployment code and check that B stays queued.

Cedar, AWS's authorization language, shows how to check for gaps between a model and running code. The team models the access rules in Lean and proves properties of that model. The production implementation is written in Rust. Feeding both the same request lets the team pinpoint the input on which their decisions differ.[^9]

{% raw %}
```mermaid
%%{init: {"flowchart": {"nodeSpacing": 20, "rankSpacing": 25, "padding": 8}, "theme": "base", "themeVariables": {"primaryColor": "#f0f6f8", "primaryTextColor": "#193745", "primaryBorderColor": "#73929c", "lineColor": "#496570", "edgeLabelBackground": "#ffffff"}}}%%
flowchart TB
    accTitle: How Cedar compares its model with its implementation
    accDescr: One generated request is evaluated by the Lean model and the Rust implementation. Different allow-or-deny decisions identify a mismatch for that request.
    R["One generated access request"]
    R --> M["Lean model"]
    R --> P["Production Rust code"]
    M -->|Allow or deny| C{"Same decision?"}
    P -->|Allow or deny| C
    C -->|Yes| Y["Match on this input"]
    C -->|No| N["Investigate this input"]
```
{% endraw %}

For a release, the team checks that the model, proofs and comparison tests are all up to date.

## 5. Applying TLA+ to brief pack billing in EncBird

### Turning tomorrow’s meeting into today’s English practice

At an intermediate level of English, you can know the words and still draw a blank when you need them. I think the main reason is **how unfamiliar the situation is**. Even in my native Korean, words that usually come easily can desert me when I stand in front of an audience or sit down across from someone on a blind date. Studying more Korean does little for the nerves I feel before a presentation. If I give the talk to a few colleagues and take an unexpected question, the real presentation is at least my second time in that situation.

That is the kind of practice I built the **brief pack** for in EncBird, an English-learning app I run. The aim is to rehearse **what I need to say in a situation that's coming up**, including how to respond when the other person speaks. That's why I think the pack is most useful when a learner connects EncBird MCP to an agent that can already read their calendar. MCP (Model Context Protocol) lets the agent request material from EncBird and retrieve the finished pack.[^10]

Suppose I have a meeting with an overseas partner tomorrow to agree on a launch date. My agent can find the agenda in the calendar I've allowed it to read. What I contribute is my role in the meeting. If next Tuesday is the earliest my team can ship, I need to explain why Friday is difficult and agree on a new date with the partner. The agent summarizes the situation and what I need to practice. Once I confirm the summary and approve using a free pass or spending credits, it requests the pack.

{% raw %}
```mermaid
%%{init: {"flowchart": {"nodeSpacing": 20, "rankSpacing": 25, "padding": 8}, "theme": "base", "themeVariables": {"primaryColor": "#f0f6f8", "primaryTextColor": "#193745", "primaryBorderColor": "#73929c", "lineColor": "#496570", "edgeLabelBackground": "#ffffff"}}}%%
flowchart TB
    accTitle: How a calendar event and a learner’s history shape one rehearsal
    accDescr: The personal agent reads an authorized calendar and checks the learner’s role and what they need to say. EncBird receives the approved request via MCP and uses the learner’s level, dictionary and recent feedback to generate a pack. The agent retrieves it and plays the partner.
    C["My calendar<br/>Launch date meeting"]
    U["What I need to say<br/>Why Friday is too soon"]
    C --> A["My agent summarizes<br/>the situation and my role"]
    U --> A
    A -->|Approved request via MCP| E["EncBird brief pack<br/>Meeting phrases at my level"]
    L["My EncBird history<br/>Level, phrases, feedback"] --> E
    E -->|Agent retrieves pack via MCP| R["My agent plays the partner<br/>I explain and offer Tuesday"]
```
{% endraw %}

EncBird builds the pack using my English level, expression dictionary and feedback from recent practice. If I struggled to turn down a suggestion politely last time, this meeting gives me a reason to rehearse that moment. The agent plays the partner and asks, “Could you make Friday work?” I try, “Friday would be tight. Could we aim for Tuesday instead?” When the partner follows up with “Why do you need the extra time?”, I have to explain what my team still needs to do.

For me, highly personalized English practice means rehearsing tomorrow's meeting a few times using language I can handle. If I keep freezing when the partner insists on Friday, I can start again at that point. When the real meeting comes, I can spend less time searching for my opening words and more time listening to the next question.

### The amount approved at request time and charged at generation time

A request through MCP puts the pack in a queue. If the learner approved a credit charge, the deduction happens later, when a worker picks up the request and starts generation.

I wanted to check whether **the learner pays exactly what they approved, even if the price changes while they wait**. If the price stays at 3 credits throughout a test, reading the approved amount and looking up the latest price both give 3. The billing model, `BriefPackCharge.tla`, keeps the approved amount and the current price as separate values and includes an action that changes the price.

Here the price rises after approval. The values 30 and 40 are model units chosen to distinguish the prices. The two models differ in whether the worker looks up the price again before charging.

{% raw %}
```mermaid
%%{init: {"sequence": {"width": 64, "height": 30, "actorMargin": 12, "diagramMarginX": 4, "diagramMarginY": 4, "mirrorActors": false}, "theme": "base", "themeVariables": {"actorBkg": "#edf5f7", "actorBorder": "#73929c", "actorTextColor": "#193745", "noteBkgColor": "#ffeddf", "noteBorderColor": "#a65c32", "noteTextColor": "#652f16"}}}%%
sequenceDiagram
    accTitle: How a request approved for 30 gets charged 40
    accDescr: The request stores an approval of 30. The price rises to 40 while the request waits. The standard model charges the saved 30. A faulty model reads the price again and charges 40, breaking the invariant.
    participant R as Request
    participant W as Worker
    participant P as Price list
    Note over R: Store approval 30
    Note over R,P: Price rises while queued · 30 to 40
    W->>R: Read request
    R-->>W: Approved 30
    alt Standard model
        W->>W: Charge approved 30
    else Faulty model
        W->>P: Look up price
        P-->>W: 40
        W->>W: Charge 40
        Note over R,W: Charged 40<br/>Approved only 30
    end
```
{% endraw %}

```tla
ChargedAsApproved == consumeRec.present => consumeRec.amount = Approved
```

The formula says that whenever a charge record exists (`consumeRec.present`), its amount must equal the approved amount (`Approved`). The faulty model starts with a balance of 60 so it can actually charge 40. With too little credit, the charge could be rejected before TLC gets to see the mismatch.

The standard credit configuration models two copies of the same generation message. A worker can stop partway through, and a message can be delivered again. When I ran TLC on this configuration, it checked 18,676 distinct states. All the invariants held, including charging the approved amount and charging at most once. In the variant that used the price list, TLC reported a violation of `ChargedAsApproved` as expected.

How much did the Go code actually charge? I ran an integration test that writes charges and refunds to a local database (DynamoDB Local). The current price was 3 credits and the stored approval was 2. With a starting balance of 10, charging the listed price would have left 7.

![Go integration test balance. Starting at 10, the first charge leaves 8, retry leaves 8, and a refund of 2 restores 10 after the final failure.](/assets/img/2026/1211/brief-pack-balance-en.svg){: .diagram-image }

The first attempt left 8. The flat stretch at 8 shows that handling the request again incurred no second charge. After the final failure, the worker refunded the original 2.

Putting this test’s approved cost of 2 into the earlier Lean equation gives `10 - 2 + 2 = 10`. Here the test checks which amounts the Go worker records even when it runs more than once.

## Closing thoughts

Writing about the spread of the printing press, Addy Osmani observed that “the bottleneck moved from production to validation.”[^11] As books became cheaper to print, so did confident nonsense. It took longer for readers to develop ways of knowing which books to trust. Editors scrutinized manuscripts, publishers put their names behind the books they released, and scientific journals eventually called on other researchers to check a paper’s claims.

I think code is going through something similar. If the price stays fixed in an EncBird billing test, a worker could read the current price instead of the approved amount and still return the expected balance. To catch plausible-looking *slop code*, someone has to know under what conditions its behavior will diverge from the intended result. In a software factory that delegates development to agents, the checking process itself deserves the same scrutiny. If a passing result for version A lets version B deploy, running more tests can still release the wrong code.

The same problem is showing up in agents that carry out business tasks. In τ-bench, a benchmark that simulates customer service work such as airline bookings, the evaluator compares the database at the end of the conversation with the expected state.[^12] If an agent tells a traveler “I’ve changed your flight,” the question is whether the reservation now contains the flight the traveler asked for. I expect each field that adopts agents to develop its own ways of deciding which results to trust. I think we’re seeing the beginning of that process.

The tools people are reaching for at this early stage are surprisingly old. Leslie Lamport’s book on specifying systems with TLA+ came out in 2002, and Lean dates to 2013.[^13] That brings me back to the Riemann hypothesis. In November 2026, Levent Alpöge released a proof developed with Claude, and the Lean and Mathlib communities verified both the statement and the proof. Mathematician Michael Rubinstein’s guide traces some of the reasoning to the classical prime number theorem for arithmetic progressions.[^14] I thought I’d encounter Lean in a proof of a Millennium Prize Problem. What I ended up checking with it in this post was whether a function deducted the right number of credits. That’s an unexpected second life for an old idea.

[^1]: Boris Cherny, [Claude Agent SDK and Lean](https://x.com/bcherny/status/2102543349102338309)
[^2]: Lauren Tan, [All Code Is Slop (Except Mine), AI Engineer CODE 2026](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)
[^3]: Amazon, [Project C2: New AWS technique spots the rare bugs the most advanced models miss](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss)
[^4]: [Coding Agents and Software Factories Are Changing Product Development](/en/2026/11/23/software-factory-product-development.html)
[^5]: Google DeepMind, [Introducing AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/)
[^6]: [TLC Model Checker](https://docs.tlapl.us/using:tlc:start)
[^7]: [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/introduction.html)
[^8]: Lauren Tan, [On software factories and concrete verification techniques](https://x.com/poteto/status/2130046873268334977)
[^9]: AWS Open Source Blog, [Lean Into Verified Software Development](https://aws.amazon.com/blogs/opensource/lean-into-verified-software-development/)
[^10]: EncBird, [Requesting a brief pack and rehearsing with an agent](https://github.com/haandol/encbird-plugin/blob/d4285e4feeda4b1f9f0b5474a51da9ea3fe51e84/plugins/encbird/skills/encbird-learning/references/brief-pack.md)
[^11]: Addy Osmani, [Your Ambition is your Agent's Bottleneck](https://x.com/addyosmani/article/2128026328871952420)
[^12]: Shunyu Yao et al., [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045)
[^13]: Leslie Lamport, [Specifying Systems](https://lamport.azurewebsites.net/tla/book.html) · Lean FRO, [About](https://lean-lang.org/fro/about/)
[^14]: Lean FRO & Mathlib Initiative, [Lean verification of the Riemann Hypothesis](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) · Michael Rubinstein, [Alpöge/Claude proof of the Generalized Riemann Hypothesis](https://math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)
