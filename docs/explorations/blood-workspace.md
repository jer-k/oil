# Can Oil build and test offline?

Experiment on 2027-01-01 · [Issue #1](https://github.com/jer-k/oil/issues/1) · [Q13](../questions.md#building-the-first-model-and-tool-loop) · [D20](../decisions/eval-package.md)

The workspace has two local packages. `oil.eval` declares a dependency on `oil.agent`. At the [issue #1 merge](https://github.com/jer-k/oil/commit/9bc0b76dcd21584d4d3b2b368c3b22ed6474150b), both packages contained only a namespace declaration. The original experiment added a public symbol and a native eval test to a disposable copy. We expected the test to pass and a separate consumer to build and exit successfully with only the agent package available.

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

## Check the workspace offline

The current workspace pins Blood's Lua package in [package.lock](../../package.lock). From a fresh checkout, run `blood pkg fetch` once with network access to populate an empty package cache. With a warm package cache, `BLOOD_OFFLINE=1 blood pkg fetch` verifies the dependency and prepares the workspace receipt, including when the build uses a fresh `XDG_CACHE_HOME`. If you move the object cache, export `BLOOD_PKG_CACHE` pointing to the populated package cache before running the checks.

From the root of the current Oil checkout, run the native tests, check both packages and run lint.

```sh
export BLOOD_OFFLINE=1 BLOOD_TEST_CC=clang BLOOD_TEST_TIMEOUT_MS=20000
blood pkg fetch &&
    blood test --engine native &&
    blood check &&
    blood lint
```

## Reproduce the native package experiment

From the repository root, extract the workspace and both packages from the issue #1 merge into a temporary directory. Add a public symbol and its test there, then replace the eval package with a small executable that calls the same symbol. Both stages use fresh caches and run in a separate Linux network namespace with only loopback. This requires `unshare` and enabled unprivileged user namespaces.

```sh
(
    set -eu
    scratch=$(mktemp -d)
    trap 'rm -rf "$scratch"' EXIT
    mkdir "$scratch/workspace"
    git archive 9bc0b76 workspace.blood agent eval | tar -x -C "$scratch/workspace"
    cd "$scratch/workspace"
    unshare -Urn env BLOOD_OFFLINE=1 BLOOD_TEST_CC=clang \
        BLOOD_NO_VERDICT_CACHE=1 BLOOD_TEST_PROFILE=1 sh -eu -s "$scratch" <<'SH'
export XDG_CACHE_HOME="$1/test-cache"
cat /proc/net/dev
cat >> agent/lib.blood <<'BLOOD'

pub fn workspace_probe() -> str {
    "oil.agent"
}
BLOOD
cat > eval/workspace_tests.blood <<'BLOOD'
namespace oil.eval

test "eval calls the public agent symbol" {
    assert oil.agent.workspace_probe() == "oil.agent"
}
BLOOD
blood pkg graph
blood test --engine native

mv eval ../eval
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
export XDG_CACHE_HOME="$1/build-cache"
blood pkg graph
blood build consumer.main -o ./consumer-bin
./consumer-bin
SH
)
```

In the issue #1 experiment, the namespace showed only `lo`. The first graph showed that `oil.eval` depends on `oil.agent`, which had zero dependencies. Blood compiled native test objects and reported `picked=1 executed=1 passed=1 failed=0`. The second graph listed only the consumer and `oil.agent`. Blood built `consumer.main` as a native executable, which exited with status 0. Blood resolved both graphs directly from the workspace without a lockfile or fetched packages. The check and lint also passed on the namespace-only checkout.

## Limits and next question

The experiment covers package resolution, public visibility, native testing and a native consumer build on one platform. [Issue #3](https://github.com/jer-k/oil/issues/3) introduces the model provider and faux model. [Issue #4](https://github.com/jer-k/oil/issues/4) adds recording when the loop invokes that provider.

## What we explored

- The [package guide pinned in D20](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/packages.md#L3-L44) describes local workspace members and dependency declarations. The installed compiler’s `blood guide packages` confirms the same syntax and documents the workspace compiler pin.
- [Blood’s MCP testing manifest](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/testing/package.blood#L3-L8) gave us a source example of a testing package depending on a separate library. Oil’s temporary native test and standalone consumer reproduced that dependency direction locally.
