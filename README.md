# Version Master

> A comprehensive knowledge base for software versioning across all platforms and ecosystems.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

## Overview

**Version Master** is an expert-level reference for understanding, implementing, and managing software versions. Whether you're decoding a mysterious version string, planning an API versioning strategy, or migrating between major versions, this knowledge base has you covered.

```mermaid
mindmap
  root((Version Master))
    Core Concepts
      SemVer
      CalVer
      Pre-release Tags
    Ecosystems
      Package Managers
      API Versioning
      Platform-Specific
    Infrastructure
      Containers
      Cloud Services
      Kubernetes
    Practices
      Git & Monorepos
      LTS & Support
      Advanced Patterns
```

## Quick Start

### Which version should I use?

```mermaid
flowchart TD
    A[Need to choose a version?] --> B{Is there an LTS?}
    B -->|Yes| C[Use latest LTS]
    B -->|No| D{Production use?}
    D -->|Yes| E[Use latest stable]
    D -->|No| F[Current/Latest OK]

    C --> G[✅ Safe for production]
    E --> G
    F --> H[⚠️ May change frequently]
```

### Understanding version strings

```
MAJOR.MINOR.PATCH[-PRERELEASE][+BUILD]
  │     │     │        │          │
  │     │     │        │          └── Build metadata (ignored in precedence)
  │     │     │        └── Pre-release: alpha, beta, rc
  │     │     └── PATCH: Bug fixes (backward compatible)
  │     └── MINOR: New features (backward compatible)
  └── MAJOR: Breaking changes (not backward compatible)
```

## Table of Contents

### Core Documentation

| Document | Description |
|----------|-------------|
| [00 - Overview](00-overview.md) | GPT instructions, quick reference, decision trees |
| [01 - Semantic Versioning](01-semver-deep-dive.md) | Complete SemVer 2.0 specification and best practices |
| [02 - Calendar Versioning](02-calver-datever.md) | CalVer formats, when to use, real-world examples |
| [03 - Pre-release Lifecycle](03-prerelease-lifecycle.md) | Alpha, beta, RC, canary, and release stages |
| [04 - LTS & Support Cycles](04-lts-support-cycles.md) | Long-term support, EOL policies, upgrade planning |
| [05 - Package Managers](05-package-managers.md) | npm, pip, cargo, maven, Go modules, and more |
| [06 - API Versioning](06-api-versioning.md) | REST, GraphQL, gRPC versioning strategies |
| [07 - Platform-Specific](07-platform-specific.md) | iOS, Android, macOS, Windows, Linux, browsers |
| [08 - Containers & Cloud](08-containers-cloud.md) | Docker, Kubernetes, Terraform, cloud APIs |
| [09 - Git & Monorepos](09-git-monorepos.md) | Git tags, changelogs, Lerna, conventional commits |
| [10 - Advanced Patterns](10-advanced-patterns.md) | Migration, deprecation, anti-patterns, tooling |

## Version Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Development: Start
    Development --> Alpha: Feature development
    Alpha --> Beta: Features complete
    Beta --> RC: Bug fixes done
    RC --> Stable: Final testing passed
    Stable --> Maintenance: New major released
    Maintenance --> EOL: Support period ends
    EOL --> [*]: Archived

    note right of Alpha: Unstable, incomplete
    note right of Beta: Testing, bugs expected
    note right of RC: Almost ready
    note right of Stable: Production ready
    note right of Maintenance: Security fixes only
```

## Support Timelines

```mermaid
gantt
    title Typical LTS Support Timeline
    dateFormat YYYY-MM
    axisFormat %Y

    section Node.js
    v18 Active LTS    :done, 2022-10, 2023-10
    v18 Maintenance   :active, 2023-10, 2025-04
    v20 Active LTS    :active, 2023-10, 2024-10
    v20 Maintenance   :2024-10, 2026-04
    v22 Active LTS    :2024-10, 2025-10
    v22 Maintenance   :2025-10, 2027-04

    section Python
    3.11 Full Support :done, 2022-10, 2024-04
    3.11 Security     :active, 2024-04, 2027-10
    3.12 Full Support :active, 2023-10, 2025-04
    3.12 Security     :2025-04, 2028-10
```

## Versioning Decision Matrix

| Scenario | Recommended Scheme | Rationale |
|----------|-------------------|-----------|
| Library/Package | SemVer | Consumers need compatibility info |
| REST API | URL Path + SemVer | Clear, discoverable |
| Web Application | CalVer | Time-based releases |
| Mobile App | Platform conventions | Store requirements |
| Internal Service | SemVer or CalVer | Team preference |
| OS/Distribution | CalVer | Release schedule matters |

## Package Manager Comparison

```mermaid
flowchart LR
    subgraph npm/yarn/pnpm
        A["^1.2.3"] --> A1["≥1.2.3 <2.0.0"]
        B["~1.2.3"] --> B1["≥1.2.3 <1.3.0"]
    end

    subgraph pip
        C["~=1.2.3"] --> C1["≥1.2.3 <1.3.0"]
        D[">=1.2,<2"] --> D1["Range"]
    end

    subgraph cargo
        E["1.2.3"] --> E1["≥1.2.3 <2.0.0"]
        F["~1.2.3"] --> F1["≥1.2.3 <1.3.0"]
    end
```

## Quick Reference

### Pre-release Stability Ladder

```
Production Ready    ████████████████████  stable (no suffix)
Almost Ready        ███████████████░░░░░  rc (release candidate)
Feature Complete    ██████████░░░░░░░░░░  beta
Work in Progress    █████░░░░░░░░░░░░░░░  alpha
Experimental        ██░░░░░░░░░░░░░░░░░░  nightly/canary/dev
```

### Common Version Patterns

| Ecosystem | Pattern | Example |
|-----------|---------|---------|
| Node.js | `MAJOR.MINOR.PATCH` | `22.11.0` |
| Python | `MAJOR.MINOR.PATCH` | `3.12.1` |
| Ubuntu | `YY.MM` | `24.04 LTS` |
| Chrome | `MAJOR.0.BUILD.PATCH` | `131.0.6778.87` |
| Docker | `image:tag` | `nginx:1.25.3-alpine` |
| Kubernetes | `vMAJOR.MINOR.PATCH` | `v1.31.2` |

## Use Cases

### For Developers

- **Choosing dependencies**: Understand `^`, `~`, and version ranges
- **Publishing packages**: Follow SemVer for clear communication
- **API design**: Choose the right versioning strategy

### For DevOps/SRE

- **Container tagging**: Avoid `:latest` pitfalls
- **Kubernetes upgrades**: Stay within version skew policy
- **Infrastructure as Code**: Pin provider versions

### For Engineering Managers

- **Support planning**: Understand LTS and EOL implications
- **Migration planning**: Timeline breaking changes properly
- **Risk assessment**: Evaluate version-related security risks

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Guidelines

1. Follow the existing document structure
2. Include practical examples
3. Add GPT guidance sections for AI assistant usage
4. Keep information up-to-date with ecosystem changes

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Semantic Versioning](https://semver.org/) specification
- [Calendar Versioning](https://calver.org/) specification
- [Keep a Changelog](https://keepachangelog.com/) format
- [Conventional Commits](https://www.conventionalcommits.org/) specification

---

<p align="center">
  <sub>Built with ❤️ for developers who care about versioning</sub>
</p>
