# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

This repository is **IntelliJ IDEA Community Edition** source (build `193.SNAPSHOT`, 2019.2 era): a monolithic Java/Kotlin/Groovy desktop IDE, not a multi-service web app. There is no `docker-compose` or database.

| Component | Required | Purpose |
|---|---|---|
| JDK 8 | Yes | Build and run Ant/Gradle bootstrap (`README.md`) |
| Apache Ant | Yes | `ant build` / `ant test` from repo root |
| Gradle wrapper (`build/dependencies/gradlew`) | Yes | Downloads Kotlin plugin, JBR, bundled Maven, etc. |
| Android sibling repos (`android/`, `android/tools-base/`) | Yes for full `ant build` | Clone via `getPlugins.sh` (see below) |
| Host IntelliJ IDEA (2018.2+) | Yes for IDE-based dev | `/opt/idea` in this VM (2025.3); README recommends an existing install |
| X11 display (`DISPLAY`) | Yes for GUI / GUI tests | Cloud VM provides `:1` |

### One-time system packages (not in update script)

```bash
sudo apt-get install -y openjdk-8-jdk ant
```

Set for all build commands:

```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"
export MAVEN_REPOSITORY="$HOME/.m2/repository"
export ANT_OPTS="-Xmx4g"
```

### Android plugin checkouts

`ant build` fails without Android modules. Clone matching branches (do **not** use `getPlugins.sh` as-is — `git://git.jetbrains.org` is unreachable here):

```bash
git clone --depth 1 https://github.com/JetBrains/android.git android
git -C android fetch --depth 1 origin 193.4099 && git -C android checkout FETCH_HEAD

git clone --depth 1 --branch 163 https://github.com/JetBrains/adt-tools-base.git android/tools-base
```

`android` tag `193.4099` must match `.idea/modules.xml` paths (`android-layout-inspector/`, `perfd-host/`).

### Bootstrap dependencies

```bash
cd build/dependencies && ./gradlew --no-daemon setupDependencies
```

### Build and test

| Goal | Command |
|---|---|
| Full distribution build | `ant build` (long; ~30+ min; may fail on legacy Maven artifacts) |
| Scoped unit test (example) | See below |
| Run built IDE from source | **Run \| Run** with **IDEA** config after a successful build (`README.md`) |

**Scoped test** (compiles only the target module + bootstrap, not the whole IDE):

```bash
ant test \
  -Dintellij.build.test.main.module=intellij.platform.buildScripts \
  -Dintellij.build.test.patterns=org.jetbrains.intellij.build.impl.retry.RetriableCallTest
```

Direct JUnit (after the scoped `ant test` compile step):

```bash
java -ea -cp "/workspace/out/tests/classes/test/intellij.platform.buildScripts:\
/workspace/out/tests/classes/production/intellij.platform.buildScripts:\
$HOME/.m2/repository/junit/junit/4.12/junit-4.12.jar:\
$HOME/.m2/repository/org/hamcrest/hamcrest-core/1.3/hamcrest-core-1.3.jar:\
$HOME/.m2/repository/org/codehaus/groovy/groovy-all/2.4.17/groovy-all-2.4.17.jar:\
$HOME/.m2/repository/com/jetbrains/intellij/tools/jps-build-script-dependencies/192.6825/jps-build-script-dependencies-192.6825.jar" \
  org.junit.runner.JUnitCore org.jetbrains.intellij.build.impl.retry.RetriableCallTest
```

### Known gotchas

- **Legacy Maven HTTP redirects**: `org.jenkins-ci:trilead-ssh2` pulls `jbcrypt` from `http://repo.jenkins-ci.org` (308 → HTTPS). Pre-seed `~/.m2/repository` with HTTPS downloads if resolution fails during `ant build`.
- **`rd-core` 0.191.63**: No longer on public Maven; full `ant build` stalls at `intellij.platform.ide` (~26%). Building modern `rd-core` from GitHub is incompatible with Kotlin 1.3.50 in this tree.
- **No standard npm/eslint lint** — validation is `ant build` / `ant test` / IntelliJ **Build Project**.
- **IntelliJ host IDE**: Launch with `DISPLAY=:1 /opt/idea/bin/idea.sh nosplash /workspace`. First run requires accepting the User Agreement and **Trust Project** for `/workspace`.

### Services

Only one runnable product: the IDE itself (`com.intellij.idea.Main`, working dir `bin/`). Pre-built host IDE at `/opt/idea` is used for opening this source tree; running from source requires a completed `ant build`.
