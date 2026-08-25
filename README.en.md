<div align="center">

![Codex Switcher GUI project banner](docs/assets/readme/codex-switcher-gui-hero.svg)

Figure 1 Concept landing visual for a cross-platform local Codex identity switcher

<h1>Codex Switcher GUI</h1>

<p><strong>A cross-platform desktop application planned for managing and safely switching local Codex identities</strong></p>

<p>
  <a href="README.md">简体中文</a> ·
  <a href="#scope-en">Scope</a> ·
  <a href="#security-en">Security rules</a> ·
  <a href="#release-gates-en">Release gates</a> ·
  <a href="#roadmap-en">Roadmap</a>
</p>

<p>
  <img alt="Repository status reserved" src="https://img.shields.io/badge/status-reserved_repository-f59e0b">
  <img alt="Source code not published" src="https://img.shields.io/badge/source-not_published-64748b">
  <img alt="Cross platform target" src="https://img.shields.io/badge/target-cross--platform-2563eb">
  <img alt="MIT License" src="https://img.shields.io/badge/license-MIT-22c55e">
</p>

</div>

> [!IMPORTANT]
> The repository currently contains only its license, project documentation, and presentation assets; no source code, package, configuration format, or runnable release has been published
> Architecture, interaction, and roadmap sections describe requirements to implement rather than existing capabilities

This page was reviewed on 2026-08-24 against the public repository contents and description [1]

## 1 Current status

The repository description identifies the intended project as a cross-platform desktop application for managing and switching Codex identities on local computers
Because the current commit contains no implementation files, this README separates known facts, intended scope, and release conditions

<div align="center">

Table 1.1 Repository facts

| Dimension | Current fact | Public conclusion |
| --- | --- | --- |
| Visibility | Public | Documentation, logs, and images must meet public redaction standards |
| Default branch | `main` | Current documentation is governed by this branch |
| Source code | Not published | There is no buildable or runnable program |
| Package | Not published | There is no trusted download entry point |
| Automated tests | Not configured | There are no test results to report |
| Release | None | There is no version or compatibility commitment |
| License | MIT | See `LICENSE` for the terms [2] |

</div>

<a id="scope-en"></a>

## 2 Product scope

The first release is intended to let users inspect, distinguish, and switch already-authorized local Codex identity configurations on their own devices
The application must separate choosing an identity from obtaining its credentials, and may manage only configurations that the user explicitly imports or that already exist in a supported local environment

<div align="center">

Table 2.1 Target capabilities and explicit boundaries

| Area | Target capability | Current boundary |
| --- | --- | --- |
| Identity list | Show redacted names, status, and last validation time | Never display full tokens or session material |
| Identity switch | Switch the active local identity after confirmation | Never replace it silently in the background |
| Status check | Validate that a configuration exists and is structurally valid | Structural validity does not prove remote authorization |
| Import and export | May later support confirmed encrypted migration | No format or migration promise exists today |
| Multiple platforms | Target Windows, macOS, and Linux | Actual support requires build and test evidence |
| Cloud synchronization | Outside the first-release scope | Do not upload identity material or device inventories |

</div>

## 3 Conceptual architecture

The following components define responsibility boundaries only; no framework or storage format has been selected
A future implementation should let the desktop interface access local identity storage through a constrained service and should limit audit records to secret-free event summaries

<div align="center">

Table 3.1 Candidate components

| Component | Planned responsibility | Security boundary |
| --- | --- | --- |
| Desktop interface | Present identity cards, confirmations, and results | Display redacted fields only |
| Configuration discovery | Locate supported local configuration paths | Keep paths local and out of public logs |
| Switching transaction | Back up, replace, validate, and restore on failure | Restrict writes to explicit target files |
| Secure-storage adapter | Use platform credential-protection facilities | Do not invent a plaintext secret store |
| Validator | Check structure, permissions, and post-switch status | Hide credential content in diagnostics |
| Local audit | Record time, action, result, and restore status | Omit tokens, account identifiers, and full paths |

</div>

## 4 Interaction flow

Switching should execute as a reversible transaction
An ambiguous target, failed write, or failed validation must restore the original configuration and show a secret-free explanation to the user

<div align="center">

```mermaid
%% After the user selects a redacted identity, the application confirms, backs up, switches, and validates it
flowchart TD
    A[Discover supported local configuration] --> B[Build redacted identity list]
    B --> C[User selects target identity]
    C --> D{Confirm switch}
    D -->|Cancel| B
    D -->|Continue| E[Back up current configuration]
    E --> F[Write target configuration]
    F --> G[Check structure and permissions]
    G --> H{Validation passes}
    H -->|Yes| I[Commit result and record redacted event]
    H -->|No| J[Restore backup]
    J --> K[Show failure reason and restore status]
```

Figure 4.1 Target switching transaction and failure-recovery flow

</div>

<a id="security-en"></a>

## 5 Security rules

Identity-switching software may touch access tokens, session material, account identifiers, and local paths
A future implementation must define its threat model and data lifecycle before testing with any real identity

<div align="center">

Table 5.1 Hard security gates

| Area | Minimum requirement | Verification evidence |
| --- | --- | --- |
| Secret storage | Use operating-system secure storage or a reviewed encrypted container | Platform implementation and threat model |
| File permissions | Create files with the minimum read permissions | Automated permission tests |
| Atomic switching | Treat temporary write, validation, replacement, and restore as one transaction | Fault-injection tests |
| Logging | Redact tokens, accounts, user directories, and remote addresses | Log snapshot tests |
| Screenshots | Use synthetic identities and placeholder paths only | Pixel and metadata review |
| Updates | Publish packages with verifiable provenance and integrity data | Signature or digest verification |
| Network | Do not upload identity material by default in the first release | Network-request audit |

</div>

Public issues and error reports must not include real access tokens, account email addresses, user identifiers, device names, local user directories, deployment URLs, or internal network addresses

## 6 Platform acceptance

The cross-platform claim requires build, switch, recovery, and permission tests on every named platform
Until that evidence exists, the repository states target platforms only

<div align="center">

Table 6.1 Platform release matrix

| Platform | Target artifact | Evidence required before release | Current status |
| --- | --- | --- | --- |
| Windows | Signed desktop installer or portable package | Build, install, switch, rollback, and uninstall tests | Planned |
| macOS | Signed and notarized application bundle | Build, permission, switch, rollback, and uninstall tests | Planned |
| Linux | Application package with explicit distribution scope | Build, desktop integration, permission, and rollback tests | Planned |

</div>

## 7 Usage status

There are currently no installation, launch, import, switch, or uninstall commands
Any third-party download, external page, or binary claiming to belong to this project must receive a verifiable repository-owner reference before it can be linked here

When the first executable release is published, this section must add supported platforms, system requirements, installation, a minimum success path, backup location, rollback, and uninstallation

<a id="release-gates-en"></a>

## 8 Release gates

<div align="center">

Table 8.1 First public release acceptance

| Area | Minimum deliverable | Pass condition |
| --- | --- | --- |
| Product | Frozen first-release scope and non-goals | Every capability has an observable result |
| Architecture | Data flow, permission boundary, and threat model | Every secret flow has a protection mechanism |
| Implementation | Reviewable source and locked dependencies | A clean environment can reproduce the build |
| Tests | Unit, integration, fault-injection, and privacy tests | Results record version, platform, and known failures |
| Visuals | Real application screenshots and minimum workflow demo | Synthetic identities only, with metadata reviewed |
| Release | Package, integrity data, and changelog | Download provenance maps to the current commit |
| Documentation | Bilingual install, use, recovery, and uninstall guidance | Every command is retested on supported platforms |

</div>

<a id="roadmap-en"></a>

## 9 Development roadmap

<div align="center">

Table 9.1 Suggested milestones

| Stage | Deliverable | Exit condition |
| ---: | --- | --- |
| 1 | Configuration scope, threat model, and synthetic fixtures | Secret and identity fields are classified |
| 2 | Read-only discovery and redacted preview | Fixture-path tests pass for all three platforms |
| 3 | Atomic switch and recovery on one platform | Fault injection restores the original configuration |
| 4 | Desktop confirmation flow and local audit | Users can identify the target and inspect the result |
| 5 | Multi-platform implementation and packages | Each platform completes an independent acceptance matrix |
| 6 | First public release | Security, documentation, visual, and release gates all pass |

</div>

## 10 Collaboration workflow

- Step 1: describe the user scenario, platform, and security boundary in an issue

- Step 2: create failing cases with synthetic identities, reserved domains, and temporary test directories

- Step 3: implement the smallest change and record its permission, path, and recovery behavior

- Step 4: update both READMEs, the threat model, test evidence, and real redacted screenshots

- Step 5: scan code, logs, images, and commit diffs for secrets and identity fields

The repository currently has no contribution template, code of conduct, or security-reporting file
Those governance files are required before accepting external implementation contributions

## 11 Project governance

The project is distributed under the MIT License; see `LICENSE` for the complete terms [2]
There is currently no version-support policy, maintainer list, vulnerability-reporting channel, or release calendar

### 11.1 References

[1] AIALRA-0, “Codex-Switcher-GUI,” GitHub repository. [Online]. Available: https://github.com/AIALRA-0/Codex-Switcher-GUI

[2] Open Source Initiative, “The MIT License.” [Online]. Available: https://opensource.org/license/mit
