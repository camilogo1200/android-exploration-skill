---
name: android-exploration
description: Explore an Android screen, feature, or application before development. Document its architecture and business flows for scope review, then create a backlog of testable vertical user stories when the user chooses to proceed. Generate a portable Compose baseline when Android project setup is requested.
---

# Android exploration

Run a business-analysis wizard for the current iteration. Its deliverable is a set of project documents that another person can use to design, estimate and implement the agreed work. Use the conversation, a specification, or the documentation in a supplied folder. Carry confirmed decisions forward and distinguish observed facts, proposals and unanswered questions. Exploration alone authorizes the documentation and relevant existing baseline checks. Scaffolding and feature implementation belong to a separately requested build step.

## 1. Establish the business outcome and the target

Read the available context first. When the outcome is unclear, ask who needs to do what and what visible result would give that action value. Find the Android application root. Distinguish an empty or documentation-only folder, a scaffold, an implemented app, and a new Android client inside a larger product. A Gradle wrapper or folder name alone gives too little evidence. If multiple apps fit, identify the plausible targets and ask which one the user means. If the root is unavailable, draft the brief in the conversation and ask for the destination before writing project documents.

| Requested scope | How far to explore in this iteration |
| --- | --- |
| Component or named screens | Describe the audience, content, requested states, actions and host contracts. If the request specifies one state, stay with it. A purely visual change can reuse existing data and architecture. |
| Feature | Follow one user outcome from its trigger through success, alternatives and material exceptions. Identify which rules, data and layer contracts must change to achieve that result. Stop at the observable outcome. |
| New app | Establish users, problem, constraints and first useful outcome. Follow the user's choice of a full first release or an iterative first slice. When that choice is open and matters, ask which they prefer. |

Use English as the default language for every app this skill generates unless the user explicitly requests another app language. Apply the choice to the launcher label, user-facing text and accessibility labels, and carry it through implementation and verification. The language of the conversation does not change the app default.

Keep the iteration boundary adjustable. Fill in implications inside it, such as what happens when two users try to claim the same item. Explain the impact and ask one focused question when business policy could lead to different outcomes. Record a reversible assumption when it permits useful progress. Offer adjacent capabilities separately and add them when the user includes them. During discovery, present one meaningful decision at a time and continue the independent analysis while waiting for an answer.

## 2. Examine and baseline the existing project

Follow the [codebase inspection guide](references/codebase-inspection.md). For an existing feature, trace a comparable path from the entry point through UI state and business behavior to data access, then back to the user. Identify actual production bindings, active libraries, compatible build tooling and relevant tests. Cite paths and symbols. Scale the inspection to the deliverable.

Run the smallest applicable existing build and test checks before proposing changes, using the project's wrapper and real module/variant tasks. Honor a read-only or analysis-without-execution request. Record commands, results, failures and missing prerequisites separately in the architecture document. For an empty folder, record the absence of an executable baseline and plan the [blank-screen bootstrap milestone](references/android-architecture-options.md#establish-the-toolchain-and-baseline). When project setup is requested, follow the [portable Compose bootstrap](references/portable-compose-bootstrap.md) for the requested profile. A setup-only request ends with its verification results.

## 3. Model the business before selecting the technology

Use the [domain and repository guide](references/domain-and-repositories.md) to identify vocabulary, actors, entities, value objects, relationships, invariants, state transitions and use cases. Describe cross-layer interfaces and their observable contracts before their implementations. Walk the model against realistic success, alternative and failure examples. Capture what is expected to happen and what must be prevented or preserved. Clarify material gaps with the user, then map domain operations to data needs.

For every local relational store created or changed by the slice, complete the [3NF and Room analysis](references/relational-modeling.md) before proposing production code. For a remote-only, file-backed or transient feature, document its actual persistence boundary and why a relational schema is outside this iteration. An existing schema can be assessed incrementally around the affected data.

## 4. Choose the delivery architecture

For new native Kotlin work, apply the preferred domain-first architecture in the [Android architecture guide](references/android-architecture-options.md). Start with domain contracts and independently testable business rules, then plan adapters and UI that consume the core. For existing apps, offer continuity alongside a bounded change for the new feature. Explain integration points, migration cost, testability and where the chosen design applies. Reuse an explicit user decision. Keep an unanswered architecture choice marked as proposed.

## 5. Deliver the business documents and ask for a decision

Follow the [documentation and review workflow](references/iteration-handoff.md). In the owning application's `docs/business/`, write `architecture.md` with an explanation, a logical-view diagram and a separate component-view diagram showing the layers and their contents. Write one Markdown file per in-scope feature describing its complete flow in business language. Link the architecture and feature files, verify the links and diagrams, then give the user the links and summarize the scope and material open questions.

Ask **“Would you like to review or revise this scope first, or should I create the technical backlog from it now?”** Wait for the user's choice before drafting any backlog, including a preview in chat, a placeholder file or edits to an existing backlog. An initial request that mentions a backlog still goes through this checkpoint after the user has the documents. If they choose review, address the feedback in the business files and present the revised scope. If they later explicitly choose backlog creation for that scope, proceed directly.

## 6. Create the technical backlog when requested after review is offered

Create or update one file, `docs/technical/backlog.md`. Group stories by feature. Each story delivers a user-visible outcome through the relevant UI behavior, domain rule and data effect, with testable acceptance criteria and a TDD mapping. Put necessary technical tasks inside the story they enable. Verify links back to the reviewed business documents, check story dependencies, and identify the first ready slice.
