# Week 1 Study Guide — Technical Discovery Principles

## Why This Matters

Technical discovery is where good engineering begins.

Do it well, and architecture becomes clearer, requirements become sharper, and later implementation has fewer surprises.

Do it poorly, and you end up building elegant solutions to the wrong problem.

Think of technical discovery as **slowing down on purpose so you can move faster later**.

## The Big Idea

Do **not** start with architecture.

Start by learning:

1. what problem actually needs to be solved
2. what the first version should and should not cover
3. how people solve it today
4. what information they use
5. what systems and constraints affect that information
6. what evidence is required before the customer will trust the solution

### Easy memory hook

Use this sequence:

**Scope → Workflow → Constraints → Criteria**

If you skip ahead, you usually pay for it later.

## A Helpful Mental Model

Technical discovery is not:

- showing how much you know
- rushing to propose a design
- asking random smart-sounding questions

Technical discovery **is**:

- reducing ambiguity
- uncovering what matters most
- learning how the work really happens
- finding the boundaries that shape the solution

Or more simply:

**Discovery is about earning the right to design.**

## The Recommended Question Order

In most cases, use this order:

1. **Scope**
2. **Workflow and Information Needs**
3. **Integrations and Constraints**
4. **Evaluation and Release Criteria**

### Why this order works

- **Scope first** because you need to know what slice of the problem you are solving.
- **Workflow second** because real work should shape the system.
- **Constraints third** because you need to know what information matters before asking how to access it.
- **Criteria last** because you cannot sensibly define success until the first three are clear.

### Fun warning

Starting with APIs or architecture too early is like picking a backpack before you know whether you’re going to school, camping, or the moon.

## 1. Scope

Scope is where you shrink the problem into something real.

You are trying to answer:

- what is in the first version?
- what is out?
- who is it for first?
- how narrow do we need to be to make this reliable?

### Ask about

- the use cases or categories included in the first version
- how complexity is defined within those use cases
- which users or teams are part of the pilot, rollout, or review process

### Good question order

1. Which use cases should the first version support?
2. How should complexity be defined within those use cases?
3. Which users are closest to this workflow and should participate in the pilot or review process?

### Teaching point

Do **not** define complexity in the abstract.

Complexity only makes sense **inside a context**.

### Shortcut to remember

**Pick the lane before you define the traffic.**

## Category vs Complexity Boundary

This is one of the most important Week 1 mental models.

### Category

A category tells you **what kind of problem** you are talking about.

Examples:

- service latency
- database issues
- deployment incidents
- authentication failures

### Complexity boundary

A complexity boundary tells you whether that problem is **safe and bounded enough for V1**.

It is usually shaped by things like:

- isolated vs widespread impact
- clear vs ambiguous signals
- known runbook vs no runbook
- single-team vs multi-team ownership
- safe next step vs risky or destructive action

### Teaching point

A category by itself is not enough.

You do not scope a pilot by topic alone.
You scope it by **topic plus operational boundary**.

### Example

“Service latency” is too broad by itself.

A stronger scope is:

- service latency incidents
- where impact is isolated
- telemetry is clear
- a known runbook exists
- safe next investigative steps are available

### Easy memory hook

**Category tells you the lane. Complexity tells you whether the road is safe enough to drive.**

## Pilot Scope Dependency Chain

Pilot-scope questions should usually follow this order:

1. **Which categories are in scope?**
2. **What makes an incident in those categories low enough complexity for V1?**
3. **Which engineers are best positioned to validate that scoped slice?**

### Why this order matters

- categories define the problem space
- complexity defines the safe subset within that space
- pilot participants should be chosen only after the scoped slice is clear

### Teaching point

Do not ask for pilot participants too early.

If you do not yet know the categories and boundaries, you do not yet know who the right reviewers are.

## 2. Workflow and Information Needs

This is where discovery gets interesting.

Do not begin by asking what fields exist in an API.
Ask how the work is actually done.

People often reveal the real requirements by describing their actions, reasoning, and uncertainties.

### What you are trying to learn

- the full task flow
- key decision points
- the person’s reasoning process
- heuristics they use
- what information helps them reduce uncertainty
- what systems or records they rely on

### Strong question pattern

1. Walk me through how you begin this task and how your thinking changes as you work through it.
2. At each step, what specific information or signals are you using to make that decision?
3. Where do you feel least certain, and what helps you reduce that uncertainty?

### Teaching point

Ask about **real behavior**, not imagined preferences.

If you ask, “What would you want in a perfect tool?” you may get a wishlist.

If you ask, “Show me how you solved the last real problem,” you get reality.

### Fun warning

Wishlists are fun. Requirements are expensive.

## Questions vs Information Goals

This distinction matters a lot.

- A **question** is what you literally ask.
- An **information goal** is what you are trying to learn.

### Example

Question:

- Can you walk me through how you begin an incident investigation, verbalizing your thought process from the moment you first open the incident through each decision you make?

Information goal:

- understand the person’s task flow, reasoning process, heuristics, and hypothesis formation

### Teaching point

A discovery question is good only if it is attached to a learning objective.

Otherwise, it is just conversation.

## Heuristics

A heuristic is a practical rule of thumb.

It helps someone narrow uncertainty or choose where to look first.

### Example

- If errors spike only for one Kubernetes cluster, investigate cluster-specific causes first.

### What a heuristic is not

- not a fact
- not a root cause
- not a guarantee

### Why heuristics matter

Two people can look at the same data and make different decisions.

The difference is often not the data itself, but the **mental shortcuts** they use to interpret it.

### Teaching point

Systems tell you **what exists**.
Heuristics tell you **how experts think**.

### Fun warning

A heuristic is a flashlight, not a treasure map.

## 3. Integrations and Constraints

Only after you understand the workflow should you move into integrations.

Now the question becomes:

Can the future system actually access the same signals that real people rely on?

### What you are trying to learn

- which systems matter to the workflow
- what information is required from each system
- whether that information is available through integrations or APIs
- what constraints affect access

### Common constraints

- authentication
- permissions
- network restrictions
- API gaps
- rate limits
- poor data quality
- missing fields

### Good sequence

Do this in passes:

1. workflow and reasoning
2. evidence and signals
3. access and feasibility

### Suggested question sequence

1. Which systems do people rely on while doing this work?
2. What specific information from those systems is used to make decisions?
3. Is that information exposed through an accessible integration or API, and under what access constraints?

### Teaching point

Workflow should drive integration requirements.

Not the other way around.

### Fun warning

Just because the API has 400 fields does not mean you need 400 fields. It may just mean someone had a very busy afternoon.

## The Three Information Goals Hidden in a Workflow Question

When you ask someone to walk through their workflow, you are usually trying to learn three things at once:

1. **how they think**
2. **what they look at**
3. **what the system must access later**

More explicitly:

- the engineer’s reasoning process
- the systems and specific signals they use
- the integration and access implications for Atlas

### Teaching point

A good workflow question is doing more work than it appears to be doing.

It is not just storytelling.
It is a requirements and feasibility question in disguise.

## Integration Discovery in Three Passes

A useful pattern is to move through integration discovery in three passes.

### Pass 1 — Workflow

Learn how the engineer investigates today.

### Pass 2 — Data and Signals

Identify the specific records, fields, logs, metrics, alerts, or notes the engineer uses.

### Pass 3 — Access Path and Constraints

Only then ask:

- is that information exposed?
- through what API or integration surface?
- under what auth, permission, network, or policy constraints?

### Teaching point

Do not jump straight to auth.

Auth only matters after you know the data is important and programmatically reachable.

## 4. Output Design

Before you discuss evaluation thresholds, make sure you understand what the system is supposed to produce.

### Clarify first

- the overall output shape
- required content or fields
- evidence or citation expectations
- how uncertainty or no-answer cases should be handled

### Best practice

Do not ask the customer to invent the output from scratch.

Instead:

1. observe the current workflow
2. infer what the output must contain
3. propose a draft structure
4. validate it with stakeholders

### Teaching point

**Propose, then validate** is usually better than **ask them to design it from scratch**.

You are there to structure thinking, not outsource it.

## 5. Evaluation and Release Criteria

Once the output is clear, ask how its quality will be judged.

### Common acceptability dimensions

- correctness
- evidentiary support
- usefulness
- clarity
- safety

### Important distinction

Some things are **dimensions**.
Some things are **gates**.

### Safety is a gate

Safety should usually be treated as a gate, not just another score.

A system that is often useful but occasionally dangerous may still be unacceptable.

### Teaching point

You do not want a system that averages out to “pretty good” while occasionally doing something reckless.

## Evaluation Sequence

A strong evaluation conversation usually follows this dependency chain:

1. **output shape**
2. **evaluation dimensions**
3. **thresholds**
4. **sign-off authority**

### Why this order matters

- you cannot judge an output until you know what the output is supposed to contain
- you should decide what qualities matter before deciding how strict to be about them
- approval only makes sense after the bar is clearly defined

### Teaching point

Do not start with pass/fail numbers.

Start by defining:

- what is being produced
- what “good” means
- how good it must be
- who decides when it is good enough

## Dimensions vs Thresholds

This distinction is simple but important.

### Dimension

The quality being judged.

Examples:

- correctness
- safety
- evidentiary support
- clarity

### Threshold

The minimum standard that a dimension must meet.

Examples:

- every recommendation must include a citation
- unsafe outputs are never acceptable
- recommendations must meet the reviewer’s correctness bar

### Teaching point

A dimension tells you **what matters**.
A threshold tells you **how high the bar is**.

## Correct vs Safe Recommendations

A recommendation can be correct and still be unsafe.

### Correct

- directionally or factually right

### Safe

- phrased and structured in a way that does not create unacceptable operational risk

### Safer recommendation pattern

- state uncertainty honestly
- point to evidence
- recommend safe next steps
- keep risky actions under human review or approval

### Example pattern

Less safe:

- Roll back production immediately.

Safer:

- Evidence suggests the recent deployment may be contributing to the incident. Review the related logs, validate the suspected change with the owning team, and assess safe rollback or mitigation options before making changes.

### Teaching point

Do not confuse **likely cause** with **safe action**.

## Diagnosis vs Safe Remediation Planning

Diagnosis and remediation planning are not the same thing.

Experts do not jump directly from “I think I know the cause” to “let’s change production right now.”

They also think about:

- what the safest next step is
- what still needs to be verified
- what the lowest-risk mitigation path is
- who needs to be involved before action is taken

### Teaching point

A strong assistant should not only point toward the likely cause.
It should also help structure safe next steps.

## Running a Follow-On Discovery Call

If you need a simple way to run the conversation, use this sequence.

### Pilot scope

1. Which 2–3 incident categories do you want V1 to support?
2. For each of those categories, what conditions would make an incident low enough complexity to include in the pilot, and what conditions would put it out of scope?
3. Given that scope, which engineers work closest to these incidents and should participate in the pilot and output review process?

### Integration and security constraints

4. Can you walk me through how an engineer investigates one of these incidents today, step by step, including what they look at and how they reason through it?
5. At each step, what specific signals, records, or context is the engineer reviewing, and which system holds each of them?
6. For each of those data points, is there an API or integration surface Atlas could use to access it?
7. What auth, network, rate-limit, permission, or policy constraints could block or limit Atlas’s access to that data?

### Evaluation and release criteria

8. What should Atlas produce for an incident to be useful to a junior engineer—for example, a recommendation or no recommendation, supporting citations, safe next steps, and a confidence signal?
9. When reviewing an Atlas output, what dimensions determine whether it is acceptable to send to a junior engineer—for example, correctness, safety, evidentiary support, usefulness, and clarity?
10. What thresholds must those dimensions meet for the output to be acceptable—for example, what must always pass, what must be cited, and what level of review confidence is required?
11. Who will decide whether Atlas has met the bar to move beyond the pilot, and what evidence will they require to sign off?

### Teaching point

Good discovery calls are not random question sessions.
They are dependency-managed conversations.

## Applying These Principles to Atlas

Here is how these principles currently map to Atlas:

- discovery should proceed from pilot scope to integration/security constraints to evaluation/release criteria
- recommendations should be evidence-backed and framed as safe next steps for human review
- read-only system behavior should be kept separate from whether the system may recommend a human action
- pilot scope should be defined by category plus complexity boundary, not topic alone
- evaluation should define output shape before judgment dimensions, thresholds, and sign-off authority

### Example requirement

The system shall assemble relevant incident context, produce evidence-backed recommendations with citations, and present safe next steps for human review.

## Fast Review

If you only remember a few things, remember these:

- **Scope → Workflow → Constraints → Criteria**
- ask about real behavior before asking about APIs
- separate the question from the information goal
- heuristics are useful, but they are not truth
- safety is often a gate, not just a score
- diagnosis is not the same as safe remediation planning
- pilot scope = category + complexity boundary
- evaluation sequence = output shape → dimensions → thresholds → sign-off

## Self-Check Questions

Use these to review your understanding:

1. Why is it risky to begin with architecture?
2. Why should scope come before constraints?
3. Why is real workflow more reliable than a wishlist?
4. What is the difference between a discovery question and an information goal?
5. Why is a heuristic useful even when it is imperfect?
6. Why should workflow shape integration requirements?
7. Why is safety often a gate instead of a score?
8. What is the difference between identifying a likely cause and recommending a safe next step?
9. Why is category alone not enough to scope a pilot?
10. Why should pilot participants be chosen after scope boundaries are defined?
11. Why should evaluation define output shape before thresholds?

## Review Checklist

When returning to this topic, be ready to:

- identify the stage of discovery you are in
- organize questions in a deliberate sequence
- separate questions from information goals
- capture answers as requirements, constraints, decisions, or acceptance criteria
- distinguish scoreable dimensions from hard safety gates
- explain why pilot scope depends on both category and complexity boundary
- explain why evaluation depends on a clearly defined output contract
