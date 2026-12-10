# Inspect an Android codebase

## Locate the product and classify the evidence

Start with a read-only inventory of the selected directory. Use `rg --files`, the workspace settings and relevant nested folders. Exclude generated builds, dependency caches and vendored sources from the first pass. Inspect module paths mapped in settings, including custom directories, included builds and convention plugins. The target may sit under `mobile/`, inside a monorepo, or beside a backend. A newly opened folder can contain a mature app.

| Evidence | Initial interpretation | Next check |
| --- | --- | --- |
| Empty folder | New workspace | Follow the [name-first opening](../SKILL.md#1-open-the-project-and-start-discovery) before creating the project. |
| Design files or specifications | Product material exists, with no Android implementation observed | Read the brief and reuse its business context. Ask about an existing code location if the brief implies one. |
| Android build configuration, default launcher and template content | Scaffold or early implementation | Check for meaningful behavior, feature code, real integrations and tests. Record configuration separately from architecture decisions. |
| Application module, registered entry point and reachable product behavior | Implemented Android app | Follow the relevant feature and identify its boundaries, dependencies and conventions. |
| Library module, sample app, multiple app modules, flavors or cross-platform host | Possible supporting module, demonstration target or multiple products | Resolve the target from the brief, settings, manifest and entry points. Distinguish a sample from the shipped app. Clarify when the choice changes the work. |

If access is partial, describe the observed boundary. A missing file in one directory can only establish what was visible there. Avoid inferring that the entire product is new, has no persistence or has a particular architecture.

## Trace production behavior, then check its surroundings

| Question | Evidence to follow |
| --- | --- |
| What builds and runs? | Read settings, module build scripts, plugin aliases and convention-plugin definitions, the manifest and launcher or navigation host. Identify the relevant source set, build variant, SDK constraints, Kotlin/Java mix and target form factor when they affect the feature. |
| How does a user action travel? | Start at a real route, Activity, Fragment, Compose destination or shared UI entry. Follow the event to the state owner or presenter, the operation or repository, its data source, and the result or error back to the UI. Identify lifecycle handling and the source of truth. |
| How is the code organized? | Compare module dependencies and package responsibilities. Inspect who may call whom and where models cross a boundary. If legacy and new features use different approaches, identify which neighbor the proposed work will actually touch. |
| How are dependencies built? | Find constructor calls, factories, service locators, Hilt/Dagger bindings, Koin modules or another composition root. Check application, screen and data lifetimes where relevant. Follow the implementation selected in the target variant. |
| Which technologies are actually used? | Resolve Gradle aliases, BOMs, convention plugins and lockfiles where available. Pair a declared dependency with its use in reachable production code. A catalog entry, a test-only dependency, an unused import and an active binding support different claims. State an unknown version when a platform or external build supplies it. |
| How are data and failure handled? | Follow database/DAO access, DataStore, files, a network client or in-memory state. Check where writes commit, what survives process death, and how failures reach the user. Investigate migrations, caching or sync only where the feature depends on them. |
| What is the established test strategy? | Find analogous unit, repository, migration, Compose, View or instrumentation tests. Note the seams for fakes, the tested behaviors and the relevant existing commands. Distinguish reading a test from running it. |

Record findings with enough detail to reproduce them. For example, a useful statement would name the launcher route that creates a ViewModel, the production binding that selects the repository implementation, and the method where it writes. A statement such as “the project uses Clean Architecture” needs evidence about responsibilities and dependency direction. Folder names are a starting hypothesis. For a product-wide review, compare at least the materially different paths you find and identify where a generalization stops holding. For a single feature, expand the search only when a dependency, unexplained behavior or contradiction changes the brief.

## Turn observation into an expectation

For the requested change, name the existing entry point, likely owner of state, data or service contract, reusable dependency and acceptance evidence. If a spec says drafts survive an app restart but the implementation only retains them in memory, report the discrepancy. Ask whether persistence is part of this delivery before estimating a storage change. If documentation and code diverge, show both sources and the decision needed. Mark any proposed structure or new dependency explicitly.
