# Bazel Swift Exploration

Small, working prototypes of Bazel build and test tooling written in Swift. Each one takes a single Bazel feature that is usually handled with shell scripts or a vendor product (the Build Event Protocol, test outputs, credential helpers, Xcode result bundles) and builds a typed Swift tool around it.

Everything builds with Bazel 7.3.1 via Bzlmod, `rules_swift` and `rules_apple`.

## Explorations

| Exploration | What it shows | Try it |
| --- | --- | --- |
| [Build Event Protocol](src/bep) | Parsing the binary BEP stream into Swift types, plus a Swift gRPC **Build Event Service** that receives a live build's event stream and flags flaky tests as they happen | `make bes_server`, then `make build_bes target=//...` |
| [Test undeclared outputs](src/test_undeclared_outputs) | A hermetic snapshot-testing workflow. Tests write new snapshots to `TEST_UNDECLARED_OUTPUTS_DIR` and read references from runfiles, and a CLI finds the recorded snapshots in the BEP and copies them back into the workspace | `make test_undeclared_outputs_demo` |
| [XCResult parsing](src/xcresult) | Swift `Codable` models generated from `xcresulttool`'s format description, used to decode the `.xcresult` bundle a Bazel iOS test run produces (work in progress) | `make xcresultparser_demo` |
| [Credential helper](src/credential_helper) | A Swift implementation of Bazel's [credential helper protocol](https://github.com/bazelbuild/proposals/blob/main/designs/2022-06-07-bazel-credential-helpers.md), used to fetch a dependency from a private GitHub repository | `make credential_helper_demo github_access_token=<token>` |

Each folder has its own README with details.

## Requirements

- macOS with Xcode
- [Bazelisk](https://github.com/bazelbuild/bazelisk) (picks up the pinned Bazel version from `.bazelversion`)

## Why

Bazel exposes a lot of structured data (build events, test outputs, action results) that most teams never read directly. These prototypes test how far a small amount of Swift can go in turning that data into useful developer tooling, such as flaky-test detection, snapshot recording and result parsing, without leaving the build graph.
