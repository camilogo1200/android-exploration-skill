---
name: android-exploration
description: Explore an Android app, feature, or screen from its business context. In an empty folder, ask for the app name and delegate Compose setup while discovery continues. Document the agreed scope before offering a technical backlog.
---

# Android exploration

Use the conversation and supplied project materials to discover what the user wants to achieve. Carry confirmed decisions forward and distinguish observed facts, proposals and unanswered questions. The empty-folder flow below starts a runnable base. Product feature implementation requires a separate request.

## 1. Open the project and start discovery

Inspect the selected folder and supplied brief first, including hidden entries and nested Android modules. An empty target contains no project material beyond incidental version-control or OS metadata. Treat a folder with specifications, another product, a scaffold or an implemented app as existing work. If several Android roots fit, ask which one the user means. If the root is unavailable, continue discovery in chat until the user supplies the destination.

**Empty folder — name, then setup.** Ask only **“What would you like to name the application?”** For the usual invocation, explain that submitting the name starts the Compose base in a child folder of that name. For an explicit planning-only or read-only request, describe the folder as proposed and proceed directly to discovery after naming. Wait for the user's reply before creating files or launching a setup agent. An app name explicitly supplied in the invocation counts as the answer. Keep its display spelling and spaces. Resolve the folder as one portable child of the selected directory. If the name would escape the parent, is invalid on a supported host, or collides with existing work, settle the folder name before writing.

Once the name is submitted for setup, delegate creation of the folder and the [portable Compose baseline](references/portable-compose-bootstrap.md) to **one sub-agent**. Give it the resolved destination, app name, chosen language and any explicit setup constraints. Assign it the scaffold, build and applicable runtime checks. Ask it to return the project path, APK path, checks actually run and any blocker. The main agent owns the conversation and discovery documents. In the same turn, tell the user in chat where setup has started and begin business discovery unless they requested setup only. Continue the interview while the worker runs. Collect its results before closing the setup milestone. If delegation is unavailable, say so, continue the interview and complete the same setup locally.

**Existing project.** Use its application root and supplied context. Go directly to business discovery. If the folder contains only specifications or other work, use the brief to identify the intended Android target. When there is no owning app root, agree on the document destination before writing.

**Business context, then scope.** Start with **“Who is this for, what problem are they facing today, and what outcome would make a difference?”** Give the user room to explain. Reflect the goal in their terms and clarify a material gap if needed. Once the outcome is understood, ask **“For this iteration, would you like to explore the whole application, one feature, or one screen?”** A whole-app choice may cover a new product or an existing one. A feature or screen can be the first slice of a new app. Reuse answers already given. A request expressly limited to project setup ends with its verification results.

| Requested scope | How far to explore in this iteration |
| --- | --- |
| Whole application | Establish users, problem, constraints and first useful outcome. Agree on the release boundary or an initial slice. |
| One feature | Follow one user outcome from its trigger through success, alternatives and material exceptions. Identify the rules, data and layer contracts it needs. |
| One screen | Describe its audience, content, requested states, actions, components and host contracts. If the request specifies one state, stay with it. |

Use English as the default language for every app this skill generates unless the user explicitly requests another app language. Apply the choice to the launcher label, user-facing text and accessibility labels, and carry it through implementation and verification. The language of the conversation does not change the app default.

Keep the iteration boundary adjustable. Fill in implications inside it, such as what happens when two users try to claim the same item. Explain the impact and ask one focused question when business policy could lead to different outcomes. Record a reversible assumption when it permits useful progress. Offer adjacent capabilities separately and add them when the user includes them. During discovery, present one meaningful decision at a time and continue the independent analysis while waiting for an answer.

## 2. Examine and baseline the existing project

Follow the [codebase inspection guide](references/codebase-inspection.md). For an existing feature, trace a comparable path from the entry point through UI state and business behavior to data access, then back to the user. Identify actual production bindings, active libraries, compatible build tooling and relevant tests. Cite paths and symbols. Scale the inspection to the deliverable.

Run the smallest applicable existing build and test checks before proposing changes, using the project's wrapper and real module/variant tasks. Honor a read-only or analysis-without-execution request. For a newly named project, use the setup agent's evidence for the [blank-screen bootstrap milestone](references/android-architecture-options.md#establish-the-toolchain-and-baseline). Record commands, results, failures and missing prerequisites separately in the architecture document when discovery is in scope.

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
