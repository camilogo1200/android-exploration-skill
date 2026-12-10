# Android Exploration

A Codex skill for Android developers and product teams deciding what to build and how to test it. Bring an existing app or a specification. In an empty folder, the skill asks for the app's name and starts a runnable Compose project while you discuss the business problem.

[Download the skill](https://github.com/camilogo1200/android-exploration-skill/raw/refs/heads/main/dist/android-exploration.zip) · [Install and try it](#install-and-try-it) · [Walk through a library checkout](#a-library-checkout-from-request-to-backlog) · [Build a Compose app](#build-a-compose-app)

![A green Android robot studies branching routes on a layered paper map that unfolds into a phone.](android-exploration-hero.webp)

## Install and try it

1. Download the ZIP above and extract its `android-exploration` folder into your Codex skills directory. The default entry point is `~/.codex/skills/android-exploration/SKILL.md`. If you set `CODEX_HOME`, place the folder in its `skills` subdirectory.
2. For a new app, open an empty folder in Codex and enter `$android-exploration`. For an existing project, open its root and describe what you want to explore.

```text
$android-exploration Explore checking out a library copy from its detail screen.
Trace what already exists. Describe what the librarian sees if another
librarian checks out the same copy first. Let me review the scope.
```

### What happens when you start

1. **Name the app in an empty folder.** The first question is “What would you like to name the application?” If you enter `Field Notes`, a setup sub-agent creates the base project in `Field Notes/`. A name supplied in the opening request is enough to begin. For an existing app, the skill uses its project root and skips the naming step.
2. **Describe the business context.** The main agent tells you where setup is running and asks who needs the app, what problem they face today and what success looks like. You can discuss that outcome while Gradle runs. An explicit planning-only request keeps setup on paper.
3. **Choose this iteration's scope.** Once the goal is clear, choose the whole application, one feature, or one screen. A new project can begin with a single screen. If you already supplied the goal or scope, the skill carries that answer forward.

| Ask about | What the skill follows |
| --- | --- |
| **Whole application** | The audience, problem, constraints and first useful outcome, with an agreed release boundary. |
| **One feature** | One outcome from its trigger through success and meaningful exceptions. Existing architecture and data contracts show where the work belongs. |
| **One screen** | The people using it, its content, the requested states and actions, and what its host supplies. A request about an empty state can stay that small. |

## A library checkout from request to backlog

Two librarians open the detail page for the same physical copy. Both screens say *Available*. The first librarian checks it out. What should the second librarian see when they tap **Check out**?

**Start with the running app.** The skill finds the actual application module and follows the existing detail screen through its ViewModel, use case and repository. It identifies the production data source and runs the smallest relevant build and tests using the project's wrapper. This establishes which behavior already works and which tests still need to be written. [Codebase inspection guide](android-exploration/references/codebase-inspection.md)

**Agree on the rule.** Suppose the team decides that a copy can have one active loan and the server settles simultaneous requests. The second librarian should see that the copy is on loan, and the original loan must survive. Whether checkout can succeed offline is a separate product decision. These examples give the repository contract concrete success and conflict outcomes. [Domain and repository guide](android-exploration/references/domain-and-repositories.md)

**Put the decision where the team will use it.**

| Deliverable | What goes into it for this example |
| --- | --- |
| `docs/business/check-out-copy.md` | The librarian's steps, the confirmation, the competing checkout and the agreed recovery. Each in-scope feature gets its own business flow. |
| `docs/business/architecture.md` | The logical view follows the librarian checking out a copy for a reader. An available copy gets a new loan. An already-loaned copy keeps its existing loan. The component view shows how the checkout ViewModel calls the domain use case and how the data adapter implements the loan repository contract. The document also records baseline results, who controls the write and open decisions. |
| `docs/technical/backlog.md` | Once you explicitly choose to proceed at the scope review, a vertical story connects the tap, the loan rule, the persisted result and the feedback. Its test plan covers both a successful checkout and the competing request. |

If the slice creates or changes local relational storage, the skill checks keys, relationships and functional dependencies through third normal form before proposing Room entities, constraints and migrations. A remote-only checkout can use the server contract directly. [Relational modeling guide](android-exploration/references/relational-modeling.md)

The scope review is a decision point. Request revisions or ask for the technical backlog. Each resulting story has observable acceptance criteria, dependencies and a proposed first failing test. For the competing checkout, a domain test can verify the conflict outcome, a repository integration test can exercise competing writes at the chosen authority, and a UI test can verify the message the librarian sees. [Review and backlog workflow](android-exploration/references/iteration-handoff.md)

## Build a Compose app

```text
$android-exploration Create a minimal Kotlin and Compose app in this folder.
Show a blank white screen, build the debug APK, and verify the launcher label.
If a test device is available, install the APK and check the screen.
```

The minimal profile supplies a Gradle wrapper, an application module, a launcher activity and a full-size Compose surface. Generated apps default to **English**. To choose another default, say, for example, “Use Spanish as the app language.” The skill checks the packaged launcher label and app-owned text against that choice.

For an existing project, the skill compares following its conventions with a bounded change for the feature. For a new layered app, a small project can keep UI, domain and data in one module. A larger project can place independently testable capabilities in separate modules. [Android architecture guide](android-exploration/references/android-architecture-options.md)

### What an expanded foundation adds

| Capability you can request | Why it belongs |
| --- | --- |
| Material 3, Activity Compose, layout, animation and Navigation 3 | Give screens a common theme and a host for navigation and back-stack restoration. The app can start with one empty destination. |
| Lifecycle, ViewModel, coroutines and Flow | Expose screen state and collect it while the UI is active. Injected dispatchers make asynchronous transitions testable. |
| Hilt and KSP | Connect domain contracts to Android adapters and verify the generated dependency graph at build time. Core rules remain testable with fakes. |
| Retrofit, OkHttp and kotlinx.serialization | Define how remote responses become typed data. A converter can be tested with a sample response before a service endpoint exists. |
| Room, DataStore, Paging and WorkManager | Support structured records, small preferences, incremental lists and scheduled work respectively. The setup can supply dependencies without inventing a table, a feed or a background job. |
| AndroidX Core and AppCompat, JUnit 5 and MockK | Integrate the app with Android host APIs and test seams such as repositories and converters on the JVM. |

### What verification tells you

The expanded foundation keeps dependency aliases and version pins in one TOML catalog so an upgrade can be reviewed in one place. The Compose Bill of Materials (BOM) aligns the Compose libraries it manages, including Foundation and Material 3. Kotlin, Navigation 3 and Room have separate version pins and compatibility checks.

The bootstrap guide resolves compatible versions from the artifact repositories, checks the Gradle graphs and compiler classpaths, and records the JDK, SDK and results. It covers wrappers for Windows and macOS, executable permissions for `gradlew`, and choosing an emulator image for the host CPU. [Portable Compose guide](android-exploration/references/portable-compose-bootstrap.md)

A reference run on **Windows 11 x86_64** built an expanded app with JDK 21. Three JUnit tests passed, and an Android 17 x86_64 emulator launched the app in both light and dark themes. A separate build from the extracted source ZIP passed with Git Bash. Native macOS and ARM64 execution remain untested in that run. The install ZIP linked above contains the skill itself.
