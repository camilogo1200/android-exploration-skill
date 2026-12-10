# Android Exploration

Use this Codex skill to explore an Android screen or feature, document its architecture, and prepare a backlog when requested. It can also generate and verify a portable Kotlin and Jetpack Compose project.

## Installation

1. [Download the skill ZIP](https://github.com/camilogo1200/android-exploration-skill/raw/refs/heads/main/dist/android-exploration.zip).
2. Extract the `android-exploration` folder into your Codex skills directory. The default entry point is `~/.codex/skills/android-exploration/SKILL.md`. If you set `CODEX_HOME`, use its `skills` subdirectory.
3. Invoke `$android-exploration` in a Codex chat. For example, “Create a minimal Android app with a blank Compose screen. Use English for the default app resources and verify the launcher label in the debug APK.”

The [skill entry point](android-exploration/SKILL.md) describes the exploration and setup workflows. The [portable Compose guide](android-exploration/references/portable-compose-bootstrap.md) covers version selection, Maven metadata checks, and build and launch verification on Windows and macOS.
