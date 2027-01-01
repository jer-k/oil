# Can Oil build and test offline?

Experiment on 2027-01-01 · [Issue #1](https://github.com/jer-k/oil/issues/1) · [Q13](../questions.md#building-the-first-model-and-tool-loop) · [D20](../decisions/eval-package.md)

The workspace has two local packages. `oil.eval` declares a dependency on `oil.agent` and its one native test calls `oil.agent.workspace_probe()`. We expect the test to read the string `"oil.agent"` and a separate consumer to build and exit successfully with only the agent package available. The probe is temporary and leaves Oil’s runtime API open.

## Setup

The verified environment was Linux x86-64 on Jeremy’s laptop with Clang 22.1.8 on `PATH`. [The workspace](../../workspace.blood) pins Blood 0.0.30. The official Linux release binary reports compiler revision `b47e811c` and standard store vintage `0a10e4f8`. The release tag points at `c28f09053cb2fdabfd3bd6ee6aa8222ad3614309`. The installed binary matched the archive binary byte for byte. [Blood v0.0.30 release](https://github.com/anomalyco/blood/releases/tag/v0.0.30) · [Tagged source revision](https://github.com/anomalyco/blood/commit/c28f09053cb2fdabfd3bd6ee6aa8222ad3614309)

Use the existing Blood install if it reports the version below. To reproduce the verified Linux x86-64 setup, put Clang 22.1.8 on `PATH` and unpack the verified Blood release in a temporary directory. Keep the binary beside the bundled `std-store`. The download is the online part of setup.

```sh
oil_toolchain=$(mktemp -d) && (
    archive=blood-0.0.30-linux-x86_64.tar.gz
    cd "$oil_toolchain" &&
        curl -fsSLO "https://github.com/anomalyco/blood/releases/download/v0.0.30/$archive" &&
        printf '%s  %s\n' 634709a5df3dcea0b6922ad6d48c426cfe92987f1457c4a13e678ab4915cf1ab "$archive" |
            sha256sum -c - &&
        tar -xzf "$archive"
) && export PATH="$oil_toolchain:$PATH" && blood --version && clang --version
```

Expect `blood 0.0.30 (#b47e811c, store vintage #0a10e4f8)` and `clang version 22.1.8`.

## Native test from a clean checkout

From the root of a clean Oil checkout, the repeatable test command is `BLOOD_OFFLINE=1 blood test --engine native`. The Linux verification below uses a fresh cache, disables cached test verdicts and runs in a separate network namespace with only loopback. It requires `unshare` and enabled unprivileged user namespaces.

```sh
(
    set -eu
    scratch=$(mktemp -d)
    trap 'rm -rf "$scratch"' EXIT
    unshare -Urn env XDG_CACHE_HOME="$scratch" BLOOD_OFFLINE=1 \
        BLOOD_TEST_CC=clang BLOOD_NO_VERDICT_CACHE=1 BLOOD_TEST_PROFILE=1 sh -eu <<'SH'
cat /proc/net/dev
blood pkg graph
blood test --engine native
blood check
blood lint
SH
)
```

The namespace showed only `lo`. The graph showed `oil.agent` with zero dependencies and `oil.eval` with one local dependency, `oil.agent`. Blood compiled native test objects and reported `picked=1 executed=1 passed=1 failed=0`. The workspace check passed and lint reported zero findings. The packages resolved directly from the workspace, without a lockfile or fetched packages.

## Build with the agent package alone

From the same checkout, copy the committed `agent/` directory into a temporary workspace and add a small Blood executable. This exercises native compilation and linking with the same public symbol the eval test uses.

```sh
(
    set -eu
    scratch=$(mktemp -d)
    trap 'rm -rf "$scratch"' EXIT
    mkdir "$scratch/workspace"
    git archive HEAD agent | tar -xf - -C "$scratch/workspace"
    cd "$scratch/workspace"
    mkdir consumer
    cat > workspace.blood <<'BLOOD'
Workspace {
    toolchain: "0.0.30"
    members: ["agent", "consumer"]
}
BLOOD
    cat > consumer/package.blood <<'BLOOD'
Package {
    name: "consumer"
    deps: [Dep { name: "oil.agent" }]
}
BLOOD
    cat > consumer/main.blood <<'BLOOD'
namespace consumer

pub fn main() -> u8 {
    if oil.agent.workspace_probe() == "oil.agent" { 0 } else { 1 }
}
BLOOD
    unshare -Urn env XDG_CACHE_HOME="$scratch/cache" BLOOD_OFFLINE=1 sh -eu <<'SH'
blood pkg graph
blood build consumer.main -o ./consumer-bin
./consumer-bin
SH
)
```

The graph listed only the consumer and `oil.agent`. Blood built `consumer.main` as a native executable and the executable exited with status 0.

## Limits and next question

The experiment covers package resolution, public visibility, native testing and a native consumer build on one platform. [Issue #2](https://github.com/jer-k/oil/issues/2) asks which request intent and outcome the runtime needs to commit around one model call in memory.

## What we explored

- The [package guide pinned in D20](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/packages.md#L3-L44) describes local workspace members and dependency declarations. The installed compiler’s `blood guide packages` confirms the same syntax and documents the workspace compiler pin.
- [Blood’s MCP testing manifest](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/testing/package.blood#L3-L8) gave us a source example of a testing package depending on a separate library. Oil’s [native eval test](../../eval/workspace_tests.blood) and the standalone consumer above reproduced that dependency direction locally.
