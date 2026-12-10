# Deliver scope for review, then build the technical backlog

Use the application's root in a monorepo. Read existing project documentation first. Reuse established feature names and preserve decisions, stable story IDs and unrelated work. If earlier explorations used a flat docs directory, use them as source material. Write the current deliverables in the directories below. Leave historical files in place unless the user requests a migration.

## First delivery · docs/business/

Write the architecture and one feature document for each distinct business capability in scope. A small request for a single screen can yield one short feature file. A feature that spans several screens still has one business narrative. Use descriptive filenames such as `check-out-copy.md`. Introduce the project's purpose in `architecture.md` and include a linked list of the scoped features, so the reviewer can start there. Link between business documents only where the target exists.

### architecture.md

Explain what the application enables, who uses it, how far this iteration goes and how the design supports it. Clearly identify existing behavior, proposed changes and pending decisions. Include **two distinct, labeled diagrams** inside this Markdown file. Prefer fenced Mermaid diagrams. Use two clearly labeled text diagrams if the target Markdown viewer needs a fallback. Add a short explanation immediately below each view so it can be understood without seeing the graphic.

| View | What the reader should be able to trace |
| --- | --- |
| **Logical view** | Follow an actor's goal through the capabilities, domain decisions and information involved to the business outcome. Show an important branch where it changes the result. Use business concepts and label the arrows. |
| **Component view** | Locate concrete components *inside* the UI, domain and data layers. Group them visually and label dependencies, implementations and calls consistently. Include the shared services, composition root, storage or external system only where relevant. Explain the direction of dependencies separately from the runtime flow. |

For example, these two views describe the same library checkout from different perspectives. Adapt the labels and components to the project.

**Logical view of checkout**

```mermaid
flowchart LR
    Librarian[Librarian] -->|Identifies reader and copy| Available{Copy available?}
    Available -->|Yes, confirms checkout| Loan[Loan recorded for the reader]
    Available -->|Already on loan| Occupied[Existing loan preserved]
```

The librarian can lend an available copy. An attempt to lend an occupied copy preserves the existing borrower's loan.

**Component view of checkout**

```mermaid
flowchart TB
    subgraph UI
        Screen[Checkout screen] -->|Submits confirmation| VM[Checkout ViewModel]
    end
    subgraph Domain
        Contract[Checkout use-case interface]
        UseCase[Check out copy] -.->|Implements| Contract
        UseCase -->|Claims available copy through| Port[Loan repository interface]
    end
    subgraph Data
        Repo[Local loan repository] -->|Writes atomically through| DAO[Room loan DAO]
    end
    VM -->|Calls| Contract
    Repo -.->|Implements| Port
```

Solid arrows show the contract or component a caller uses. Dashed arrows point from implementation to interface. At runtime the injected repository claims the copy through the DAO and returns the outcome to the screen through the use case.

Document the observed baseline, contracts, persistence and decisions at the depth the slice needs. Include source evidence and actual build/test results. For a greenfield app, record the white-screen milestone's actual status and the setup worker's evidence when available. Define domain models, allowed transitions, interface ownership and error handling. For relational storage, include the 3NF reasoning, keys, constraints, DAO contracts, transactions and migration implications. Identify module boundaries, dependency injection, UI state, navigation and test seams as applicable. Reconcile component names and arrows with the written architecture.

### One business-language file per feature

Tell the whole story from the perspective of the person doing the work. Cover the aspects that affect this feature.

- **Purpose and boundary.** Explain the problem, the actor, the value and what counts as completion in this iteration.
- **Entry and main flow.** Identify the trigger, prerequisites and information already available. Walk the reader through the decisions in order and describe the resulting business state.
- **Rules and other outcomes.** Explain who may act, meaningful alternatives, exceptions, recovery and what happens to prior work. For cancellation or a failed operation, identify which facts remain true. Use an example with realistic values when it resolves ambiguity.
- **Dependencies and open decisions.** Link related features and the architecture, explain handoffs in business terms, and identify assumptions or outstanding policy choices with their effect on scope.

Write “A second librarian trying to lend the same copy sees that it is already on loan.” Put the uniqueness constraint and DAO operation that enforce that rule in the architecture file. Business examples make the scope reviewable without generating story IDs, prioritization or a draft backlog.

### Offer review and wait

Verify the documents and both diagrams, then present the architecture link, feature links and a short statement of the boundary. Ask the user to choose between reviewing or revising this scope and starting the technical backlog. Wait for a reply. If the user asks a question, answer it. If they request revisions, update the affected files and diagrams and offer the choice again. If they explicitly request changes **and** instruct you to create the backlog using those changes, apply the changes first and proceed under that instruction. Acknowledgments, silence or a general sign-off with unclear next action call for clarification before backlog work. An explicit “create the backlog now” for the scope already delivered is sufficient.

Before the proceed decision, keep backlog generation pending. This includes technical drafts, preview stories in chat, empty backlog files and changes to a backlog from a previous iteration. Existing business and architecture files can describe needed infrastructure and behavioral examples at this stage.

## Second delivery · docs/technical/backlog.md

After the user chooses to proceed, create or update this single Markdown backlog. Group stories under their approved feature. Link each to the relevant business feature and architecture sections with relative paths, for example `../business/check-out-copy.md` and `../business/architecture.md`. Use the reviewed scope as the source of truth. Flag a newly discovered change that would alter it for the user's decision.

Express each story as **“As a [role], I want [goal], so that [benefit].”** Choose the smallest behavior a user can complete or observe and a tester can demonstrate independently with stated prerequisites. Show the UI action and feedback, the business decision, and the data read, write or preserved state that make the outcome real. For a purely local UI change, specify its observable effect and state explicitly when existing data is reused or no storage change is needed. Keep setup, repositories, migrations and component work as tasks or checks attached to their first consuming story. If the slice is too large, split by distinct outcomes, simpler cases or recoverable alternatives that deliver value individually.

Show the feature and story dependencies as a tree or an edge list. Draw a directed acyclic graph when a story has multiple prerequisites. Define the arrow direction, list prerequisite IDs on each story, distinguish required dependencies from optional sequencing and identify the first ready work. Check for unknown IDs, self-dependencies and cycles. If two stories depend on each other, revisit the boundary, split the shared contract or deliver them as one usable slice. Record why a prerequisite exists.

### Fields for each story

| Field | What makes it useful |
| --- | --- |
| ID, feature, title and status | A stable reference, an outcome-oriented title, the relevant iteration and current readiness. |
| User story and boundaries | Role, goal, benefit, what is included, and observable behavior that must be prevented or deferred. |
| Prerequisites | IDs and the contract, data or earlier outcome each supplies. Include a link to the related architecture decision or domain rule. |
| Vertical slice | Name the user interaction and visible result, the rule or state transition, and the data effect or reuse. Give a short end-to-end demonstration with realistic starting data. |
| Acceptance criteria | Give each criterion a stable ID. Use Given/When/Then or equally precise prose. Specify initial state, actor, trigger, expected outcome, persisted or preserved state and observable feedback as relevant. |
| Scenarios | Cover the main success, meaningful alternative, invalid or forbidden transition and applicable infrastructure exception. Include cancellation, conflicts, retry or offline behavior when they change the feature. Avoid generic error inventories. |
| TDD mapping | For every acceptance ID name the first failing example, test level, fixture or double, the observable assertion, and any complementary integration or UI test. Record unresolved business decisions that block the test. |

### Worked story fragment

Suppose the reviewed scope includes viewing a task's owner and reassigning it. One possible ordering is `TASK-01 → ASSIGN-01`, meaning that viewing the current owner supplies the entry point for reassignment. If the product already provides that behavior, link the existing entry point and make ASSIGN-01 ready when its other prerequisites are met. In a greenfield product, track the white-screen bootstrap as a setup task inside the first runnable story.

**ASSIGN-01 · Reassign a task**  
As a project owner, I want to assign an existing task to another eligible teammate, so that everyone can see who is accountable. Depends on TASK-01 in this example. The domain operation is AssignTask. The repository saves against an expected revision. The demonstration starts on task detail, selects a teammate and confirms, then reopens the task to verify the new owner.

| Acceptance ID | Observable criterion | First test and supporting verification |
| --- | --- | --- |
| AC1 · Success | Given owner Alex, eligible teammate June and task revision 7, when Alex confirms June and the write succeeds, reopening the task shows June as owner. | Domain test using a recording repository verifies the expected revision and new owner. Repository integration verifies saved state. UI test verifies the name after reopening. |
| AC2 · Cancel | Given June is selected in the picker, when Alex cancels, task details still show Alex and no reassignment is submitted. | ViewModel test with a fake use case checks zero invocations. Navigation test checks return to task detail. |
| AC3 · Ineligible assignee | Given the selected person is no longer eligible, when Alex confirms, the domain rejects the change, the saved owner stays Alex and the UI exposes the eligibility problem. | Use-case test checks the typed outcome and zero writes. ViewModel maps it to a recoverable state. |
| AC4 · Concurrent change | Given another client has saved revision 8, when a write expecting revision 7 reaches the authority, the newer assignment survives and the user can review the current owner. | Repository contract test exercises a stale revision via a controlled source. ViewModel test verifies that the UI presents current state without a false success. |

For an uncertain network outcome, define how the app learns whether the write committed before promising “unchanged” or offering a repeat. Keep unsettled policies alongside the affected criteria and mark the story pending that decision.

## Prepare the TDD sequence

Plan thin vertical stories with domain-first implementation inside each. Choose one observable acceptance example. In implementation, write the smallest test that fails for the intended missing behavior, run it and confirm the reason, implement just enough for green, then refactor with the suite passing. Repeat for alternatives and exceptions. Retain distinct evidence for tests planned, executed against the existing baseline, and passed during later implementation. [Agile Alliance on test-driven development](https://agilealliance.org/glossary/tdd/)

Start with business rules against fake domain repository interfaces. Test repository source selection, mapping and error semantics with controlled local and remote sources. Test actual Room constraints and migrations against a real database, and HTTP/JSON compatibility against representative wire responses. Test ViewModel transitions with injected dispatchers and one virtual scheduler. Reserve Compose or navigation tests for interactions whose correctness depends on the rendered screen or back stack. Each story is ready when the team can explain its value, prerequisites, acceptance examples and first failing test.
