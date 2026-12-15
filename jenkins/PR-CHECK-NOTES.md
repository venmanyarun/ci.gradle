# Jenkins PR check: changes made and failure analysis

Branches: `test-pr-check` (PR head) into `add-pr-pipeline`. Cells: Linux (java17, java25) x (ol, wlp).
Runtime under test: Liberty 26.0.0.6. Nothing here was run on Jenkins by the author; every Jenkins result below comes from the
console logs that were pasted into `jenkins/#N*.txt`.

Confidence labels used below:

- **Observed**: stated directly by a log line or a local run.
- **Inferred**: follows from log timings or code reading, not reproduced.
- **Unknown**: no explanation yet.

## 1. What the pipeline is

`jenkins/Jenkinsfile.<platform>.java<17|25>.<ol|wlp>` call `jenkins/buildPipeline.groovy`, which:

1. checks out ci.gradle, ci.common (`1.x`) and ci.ant (`jenkins/ci-config.yaml`);
2. selects the JDK for the cell and registers JDKs 8/11/17/25 with Gradle toolchains;
3. builds ci.ant and ci.common with Maven (`-DskipTests`);
4. runs `./gradlew clean install check -Ptest.exclude=... -Druntime=... -DruntimeVersion=... --stacktrace --info`;
5. on failure prints and archives logs, and posts a GitHub commit status per cell.

`.github/workflows/gradle.yml` was reduced to `workflow_dispatch` only (push and pull_request triggers commented out) so Jenkins
is the only PR check. **This must be reverted before merging to `main`.**

## 2. Changes made while getting the Linux cells green

| # | Change | File | Commit | Reason / suspicion | Confidence |
|---|---|---|---|---|---|
| 1 | Test JVM heap `-Xmx1536m`, TestKit daemon `-Xmx1g` on Linux (new `test.minHeap`, `test.maxHeap`, `test.testkitJvmArgs` properties; defaults unchanged) | `build.gradle`, `buildPipeline.groovy` | `809b082e` | Pods are limited to 4Gi. Defaults (3G test JVM + 3G TestKit daemon) plus Liberty servers exceed that. | Observed: java17 cells were `OOMKilled` (jnlp container at the limit) in builds `#3 (2)` and `#3 (3)`. No OOM in `#5` to `#12` after this and change 2. |
| 2 | Gradle daemon idle timeout 2 min instead of 3 h (`org.gradle.daemon.idletimeout` in `~/.gradle`, `~/.gradle/testkit`, and `-Ptest.testkitDaemonIdleTimeout`) | `buildPipeline.groovy`, `build.gradle` | `df62bbd5` | Each test spawns a TestKit daemon with its own settings; finished ones stayed resident for 3 h and added to pod memory. | Inferred. The OOM stopped, but heap and daemon changes were made together, so which one mattered is not separated. |
| 3 | Logging: tried a trimmed log (`-Ptest.ciLogging`, `testLogging` block), then reverted | `build.gradle`, `buildPipeline.groovy` | `df62bbd5`, `d74ff51a`, `a390899b` | Original request was to reduce log size. The user then asked for the full GitHub-style logs back. | Net result: `--stacktrace --info`, plus `--warning-mode=summary` on Linux (GitHub uses `--warning-mode=all`). |
| 4 | On failure, archive `compileJsp` server logs and dev mode `output.log` / `stderr.log`; also print the last 80 lines of each `compileJsp/.../console.log` to the console (Linux) | `buildPipeline.groovy` | `7671a091`, `abf6ab52` | The console only says "see console.log", so the cause of "JSP compile failed" was invisible. | Observed: the console tails are now printed (`#12`). It is not known whether the Artifacts tab received the files. |
| 5 | `DevTest.manualTestsInvocationTest`: one 60 s wait for "Tests finished." instead of 2 x 10 s | `DevTest.groovy` | `abf6ab52` | Dev mode runs a Gradle build of the test project before printing it. | Observed: passes locally (all 16 `DevTest`/`PollingDevTest` tests, about 2 min). On Jenkins java17, builds took 1m45s to 2m28s, so 60 s was still too short there. |
| 6 | Exclude `**/Polling*` on java17 Linux cells | `buildPipeline.groovy` | `8e2deb02` | Same dev mode builds take 1 to 2.5 min on java17 pods vs under 1 s on java25. Windows already excludes `Polling*`. | Observed timings; the cause of the slowdown is **Unknown** (see 3.1). |
| 7 | `BaseDevTest.startProcess`: server start wait 120 s to 300 s, "dev mode running" wait 60 s to 180 s | `BaseDevTest.groovy` | `6b5ab12a` | `TestMultiModuleEarNoJavaPluginDevMode` failed in setup waiting for `CWWKF0011I` (`#10 (1)`). | Inferred. It failed once and passed in later runs. |
| 8 | Build ci.ant from the author's fork branch, then revert to `OpenLiberty/ci.ant` `main` | `ci-config.yaml` | `6b5ab12a`, `2ac0e53e` | Suspected the released `CompileJSPs` wait loop. | Observed: made no difference, because Gradle uses the released `liberty-ant-tasks:1.9.19` jar, not the `1.9.19-SNAPSHOT` Jenkins installs (see 3.2). Net change: none. |
| 9 | Exclude `**/TestCompileJSP*` on all Linux cells | `buildPipeline.groovy` | `2d7b423f` | See 3.2. A workaround, not a fix. | |
| 10 | `loose-ear-earlibs-test` `verifyAppStartTimeout` 30 to 120 | `src/test/resources/loose-ear-earlibs-test/SampleEAR/build.gradle` | `2d7b423f` | Server started in 76.8 s; the app-started message (`CWWKZ0001I`) missed the 30 s verify window (`#12`). | Observed in the log. Local run of this test failed for an unrelated reason (the sandbox could not reach Maven Central), so the change is untested. |

## 3. What is causing the failures

### 3.1 Dev mode tests slow on Java 17 pods (`PollingDevTest`, some `DevTest`)

- Observed: in `#9` (java17-wlp) small dev mode builds took 2m9s and 2m28s. The same builds take about 1 s locally and on the java25
  pods. The tests wait 10 to 60 s, so `configChangeTest`, `configIncludesChangeTest`, `generateFeatureTest`, `restartServerTest`
  and `manualTestsInvocationTest` fail.
- Observed: java25 runs the same tests with sub-second builds. Memory counters in the logs (daemons started, OOM and Metaspace mentions)
  are identical across passing and failing cells, so memory pressure does not explain the difference.
- Observed: the java17 cells run Semeru 17.0.6 (OpenJ9 0.36, 2023). The java25 cells run Semeru 25.0.5 (OpenJ9 0.63).
- Inferred, **not proven**: an old OpenJ9 build with 2 CPUs and small heaps (`-Xmx1g` TestKit, 128 MB initial) is slow on Gradle work
  (JIT and AOT warm-up, many fresh JVMs). A newer Java 17 (Temurin is also on the pod in `/opt/java/openjdk17`) would test this.
- Mitigation applied: change 6. `DevTest` still covers the same scenarios on java17.

### 3.2 `TestCompileJSP`, `TestCompileJSPSource17`, `TestCompileJSPSource17Jakarta` ("JSP compile failed")

- Observed: the failure is thrown at `CompileJSPs.execute` (ci.ant) when `waitForCompilation` returns false. It happens in every Linux cell
  (java17 and java25, ol and wlp), the compile build fails after 15 to 22 s, and the configured `jspCompileTimeout` is 35 s.
- Observed (`#12` console tails): the JSP server started in 14 to 16 s, started the application ("jspCompile started in 1 to 1.7 s"),
  reported no errors or `JSPG` messages, and was then asked to shut down.
- Observed: Gradle depends on the released `liberty-ant-tasks:1.9.19` (`build.gradle`). Jenkins builds ci.ant as `1.9.19-SNAPSHOT`
  into `~/.m2`, and the Gradle log shows the `1.9.19` jar being resolved from Artifactory. The ci.ant source build is not used by
  the Gradle tests, in Jenkins or in the GitHub workflow.
- Inferred: the released wait loop stops as soon as every JSP has a `.java` file but not yet a `.class` file at the next 1 s poll. On a
  slow pod, compiling takes longer than that, so the loop exits early and reports failure. The author's ci.ant commit
  `294fc4e` "Fix premature timeout race condition in CompileJSPs waitForCompilation" targets this.
- Not explained: ci.ant is expected to log `Failed to create: [...]` when it gives up, and no such line appears in any collected
  log. Either that message is not shown in this Gradle output, or the released jar behaves differently from `main`. This
  is why the cause is labelled inferred.
- Not reproduced: the three tests pass locally (macOS, JDK 21, `ol` 26.0.0.6, about 40 s).
- Mitigation applied: change 9 (exclude). Proper fix options: release ci.ant with the wait-loop fix and bump `libertyAntVersion`
  in `build.gradle`, or make `build.gradle` accept a version override so Jenkins uses the source build.

### 3.3 Flaky start-up timeouts (other tests)

- `TestLooseEarApplicationEarlibs.test_start_with_timeout_success` (java17-ol, `#12`): observed, the server started in 76.8 s and the
  app-started message missed the 30 s window. Fixed by change 10, untested.
- `TestMultiModuleEarNoJavaPluginDevMode` setup (java17-wlp, `#10 (1)`): failed once on the server start wait, passed in `#11 (1)`.
  Change 7 widens that wait.
- Observed: `CWWKM2011E` (timed out searching for the app-started message) also appears in tests that did not fail, such as
  `get-app-names-from-config-test` and the toolchain test. They are borderline on the same 30 s timeouts and may fail on a slower run.
- Common cause, inferred: server and Gradle start-up on these pods is several times slower than on GitHub runners
  (Liberty start of 76.8 s in `#12`, 101 s for the first server in `#8`).

## 4. Results by run (Linux)

Only what was read from the logs. Cells not listed for a build were not provided.

| Log | Cell | Result | Failing tests |
|---|---|---|---|
| `#3 (2)`, `#3 (3)` | java17 | pod `OOMKilled` | not applicable |
| `#8 (1)` | java25-wlp | SUCCESS | none |
| `#9` | java17-wlp | FAILURE | `DevTest` (config change, includes change, generate feature, manual tests), JSP tests |
| `#9 (1)` | java25-ol | FAILURE | JSP tests |
| `#10` | java17-ol | FAILURE | `DevTest` (config change, includes change, generate feature, restart), JSP tests |
| `#9 (2)`, `#10 (3)` | java25-wlp | FAILURE | `TestCompileJSP`, `TestCompileJSPSource17` |
| `#10 (1)` | java17-wlp | FAILURE | `TestMultiModuleEarNoJavaPluginDevMode` (setup wait for `CWWKF0011I`) |
| `#10 (2)`, `#11 (2)` | java25-ol | FAILURE | `TestCompileJSP`, `TestCompileJSPSource17Jakarta` |
| `#11` | java17-ol | FAILURE | `TestCompileJSP`, `TestCompileJSPSource17`, `TestCompileJSPSource17Jakarta` |
| `#11 (1)` | java17-wlp | FAILURE | `TestCompileJSP` |
| `#12` | java17-ol | FAILURE | `TestCompileJSP`, `TestCompileJSPSource17Jakarta`, `TestLooseEarApplicationEarlibs` |

Observed: `#9 (2)` to `#12` fail only on the JSP tests plus the two flaky start-up tests above. All of those logs predate changes 9
and 10, so the state of the cells after them is **not yet known**.

## 5. Before merging to `main`

- Restore the `push` / `pull_request` triggers in `.github/workflows/gradle.yml`.
- Keep `ci-config.yaml` on `OpenLiberty/ci.ant` `main` and `OpenLiberty/ci.common` `1.x` (currently the case).
- Remove the `TestCompileJSP*` and java17 `Polling*` excludes once their causes are fixed.
- Decide whether to keep the larger dev mode waits in `BaseDevTest` and `DevTest`, which also apply to GitHub runs.
- Do not commit `jenkins/#*.txt` logs or `ci.gradle.code-workspace`.

## 6. Next steps to find causes

1. Run the four Linux cells and send the logs (confirms 9 and 10 and shows what else is left).
2. For java17: try a Temurin 17 JDK from `/opt/java/openjdk17` for one cell. If the slow dev mode builds disappear, the OpenJ9 17.0.6
   build is the cause.
3. For JSP: run `TestCompileJSP` alone on a Jenkins cell with `--debug`, or check the archived `compileJsp/.../logs`, to see
   whether `Failed to create` is logged and where the loop exits.
