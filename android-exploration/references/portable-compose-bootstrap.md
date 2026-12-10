# Generate a portable Compose baseline

## Choose the requested profile

For delegated setup in an empty workspace, create the named child directory supplied by the main agent and use it as the Android application root. Recheck the destination before writing. On a retry, inspect and resume the same scaffold rather than nesting a second project or replacing existing work. Use the submitted display name for the app label and Gradle root project name, with a valid Android application ID. For explicit setup inside a larger workspace, use the agreed Android root. The minimal profile contains one application module, a launcher activity and a full-size white Compose surface. An explicit request for an expanded foundation can add the libraries and packages below.

For a layered foundation, keep a small app in one module. Make the requested package paths survive checkout or extraction. Typical paths are `ui/{screens,components,navigation,theme}`, `domain/{model,usecase,repository}`, `data/{repository,mapper}` and `di`. Place local adapters in `data/datasources/local` and remote adapters in `data/datasources/remote`. Use empty directory markers where a requested package has no implementation. Connect the theme, navigation host, lifecycle-aware Flow collection, ViewModel and DI graph to the launcher. A settings adapter or converter makes a useful integration seam. Add Room and its KSP compiler, WorkManager and Paging when requested. Their presence does not require inventing a table, scheduling work, or creating an endpoint and list. Exercise a real seam in a JUnit Jupiter test with MockK when that is the selected test stack.

## Apply and verify the app language

Put the chosen default language in the app's unqualified `res/values/` resources. Reference those strings from the manifest and Compose UI, including content descriptions. Keep any requested translations in locale-qualified resource directories so Android can fall back to the default. If the project generates a locale configuration, set `unqualifiedResLocale` to match the default resources.

Before delivery, check app-owned copy for hardcoded text in another language. Inspect the effective launcher label and default string values in the built variant with APK Analyzer or AAPT2. For a blank screen, the launcher label is enough to check. Report the chosen language and the evidence, including when only a source check was possible.

## Resolve a compatible set

1. Select a JDK 21 distribution for the host CPU. Align the Gradle daemon, Java compilation and Kotlin toolchain with the requested major. A portable daemon criterion (`toolchainVersion=21`) and `jvmToolchain(21)` let different machines use different JDK installations. Configure the local JDK discovery or `JAVA_HOME` and Android Studio's Gradle JDK as needed. Set the local SDK through Studio, `ANDROID_HOME` or an ignored `local.properties`. Keep machine paths, signing keys and credentials outside shared configuration.
2. Check the official Kotlin–AGP–Gradle compatibility range and Android Studio support, then pin the mutually supported releases. For AGP with built-in Kotlin, use its integration and align the Compose and serialization compiler plugins with the selected Kotlin version. Select a compatible KSP release and the compilers matching the Room and Hilt runtimes. Use Kotlin DSL and a TOML catalog for the expanded profile. [Kotlin toolchain compatibility](https://kotlinlang.org/docs/gradle-configure-project.html) · [AGP and Studio](https://developer.android.com/build/releases/about-agp)
3. Compare each direct artifact and plugin implementation against the stable versions in its repository's `<group path>/<artifact>/maven-metadata.xml`. Use Google Maven for AndroidX and AGP, Maven Central or the official plugin portal for the corresponding plugins and JVM libraries. Exclude prereleases and sort versions numerically. For a requested major such as JUnit 5, record the newest stable in that line and the newer overall release if they differ. Use the stable Compose BOM to align its libraries and separately check Activity, Lifecycle, Navigation 3 and Paging. Record the actual dependency resolution as well as the catalog pins. [Google Maven](https://maven.google.com/) · [Maven Central](https://central.sonatype.com/) · [Compose BOM](https://developer.android.com/develop/ui/compose/bom)
4. Generate both launcher scripts, the JAR and properties with Gradle's wrapper task from a verified release. Pin the distribution SHA-256. Set `gradlew text eol=lf`, `gradlew.bat text eol=crlf` and `*.jar binary` in `.gitattributes`. For Git distribution set `git update-index --chmod=+x -- gradlew` once the file is tracked and verify mode `100755` with `git ls-files --stage -- gradlew`. For a source archive write and verify executable Unix mode on the entry. Test LF and the shebang in the delivered POSIX script. [Gradle wrapper verification](https://docs.gradle.org/current/userguide/gradle_wrapper.html#sec:verification)
5. Let AAR metadata and the manifest merger verify the SDK constraints, including the minor compile SDK. A library can require a newer compile platform than the test device and another can raise the minimum runtime API. If the SDK level is unconstrained, install the required platform and adjust the project. If it is a product constraint, select a compatible dependency version and record why. Re-run the failed tasks and the end-to-end checks.

## Verify a clean checkout on each available host

Discover the installed platform/build tools, JDK, device and their versions. Install missing prerequisites through the supported SDK/JDK distribution. Use an authorized test device or a disposable AVD. Select its serial explicitly and check for an existing package before installing. Replace the sample module, application ID, activity and serial in these commands when the project differs. Put the SDK's platform-tools on PATH.

**Windows PowerShell**

```powershell
.\gradlew.bat --version
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
adb devices -l
$serial = 'emulator-5554'
adb -s $serial shell pm list packages -u dev.example.app
# Continue after confirming that the exact package is free on this test device.
adb -s $serial install .\app\build\outputs\apk\debug\app-debug.apk
adb -s $serial shell am start -W -n dev.example.app/.MainActivity
```

**macOS Terminal**

```sh
./gradlew --version
./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
adb devices -l
serial=emulator-5554
adb -s "$serial" shell pm list packages -u dev.example.app
# Continue after confirming that the exact package is free on this test device.
adb -s "$serial" install app/build/outputs/apk/debug/app-debug.apk
adb -s "$serial" shell am start -W -n dev.example.app/.MainActivity
```

For an expanded profile inspect `:app:dependencies --configuration debugRuntimeClasspath` and `debugUnitTestRuntimeClasspath`, the actual KSP processor configuration and buildscript classpath. Check unresolved edges, competing versions, generated Hilt classes and executed test counts. A successful dependency report alone can still contain failed dependencies. If Hilt rejects the Kotlin metadata version during component generation, inspect the processor classpath for `kotlin-metadata-jvm`. Test a matching reader on the processor path, or select an earlier supported compiler. Recheck the generated graph and runtime launch. A Room processor on the classpath proves availability. Generated Room implementations require a declared schema. Record which runtime behavior was exercised. Verify the resumed activity and its content after launch, covering light and dark for a themed baseline.

Choose the Studio/JDK/SDK tools for the host and the system image for the guest separately. On Windows x86_64 use an available x86_64 image with supported virtualization. For Apple silicon choose the ARM64 tools and an arm64-v8a image. Intel Mac support depends on the Studio and emulator release and image availability. Check the current Windows ARM64 support statement before promising Studio or emulator execution there. A test on Windows with Git Bash can validate the POSIX launcher, while macOS execution requires a Mac. Report host OS/CPU, guest API/ABI, APK path, actual tests and any unexecuted platform rows. [Studio host requirements](https://developer.android.com/studio/install) · [Emulator acceleration](https://developer.android.com/studio/run/emulator-acceleration)
