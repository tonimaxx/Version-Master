# Pre-release Versions & Release Lifecycle

## Overview

Pre-release versions indicate software that is not yet stable for general use. Understanding the release lifecycle helps you make informed decisions about when to adopt new versions and what risks you're accepting.

---

## The Release Lifecycle Spectrum

Software releases exist on a stability spectrum:

```
UNSTABLE                                                    STABLE
────────────────────────────────────────────────────────────────►

nightly → dev → alpha → beta → rc → stable → maintenance → EOL
   │        │      │       │      │      │          │         │
   │        │      │       │      │      │          │         └─ No support
   │        │      │       │      │      │          └─ Security only
   │        │      │       │      │      └─ Full support
   │        │      │       │      └─ Final testing
   │        │      │       └─ Feature complete, testing
   │        │      └─ Features incomplete
   │        └─ Development builds
   └─ Daily automated builds
```

---

## Pre-release Stages (Detailed)

### Nightly / Daily Builds

**What it is:** Automated builds generated every night (or more frequently) from the latest code.

**Characteristics:**
- May contain incomplete features
- May have failing tests
- No manual review before release
- Useful for tracking bleeding-edge development
- Often includes git commit SHA in version

**Version examples:**
```
1.0.0-nightly.20250115
1.0.0-nightly+20250115
2024.01.15-nightly
main-abc123f
```

**Who should use it:**
- Contributors testing their changes
- Developers tracking a critical bug fix
- Package maintainers preparing for new releases
- **NOT** production users

**Risks:**
- Could be completely broken
- No stability guarantees whatsoever
- May corrupt data or have security issues
- Can change dramatically day to day

---

### Dev / Snapshot

**What it is:** Development builds that may be published periodically (not necessarily daily).

**Characteristics:**
- Represents current development state
- May have known issues
- Used internally and by testers
- More intentional than nightlies

**Version examples:**
```
1.0.0-dev
1.0.0-dev.1
1.0.0-SNAPSHOT      (Java/Maven convention)
0.0.0-development
```

**Java/Maven SNAPSHOT convention:**
```xml
<version>1.0.0-SNAPSHOT</version>
```
- SNAPSHOTs are mutable (same version can have different contents)
- Used during development
- Should never be deployed to production
- Maven treats them specially (always fetches latest)

**Who should use it:**
- Internal development teams
- Integration testers
- CI/CD pipelines
- **NOT** external users or production

---

### Alpha

**What it is:** First stage of public pre-release testing.

**Characteristics:**
- Features are incomplete
- Known bugs and missing functionality
- API may change significantly
- Used for early feedback gathering
- May lack documentation

**Version examples:**
```
1.0.0-alpha
1.0.0-alpha.1
1.0.0-alpha.2
1.0.0-a1
```

**Typical alpha expectations:**
```
Feature completeness:     30-60%
API stability:            Low (expect changes)
Bug count:                High
Documentation:            Minimal
Performance:              Not optimized
Security review:          Incomplete
```

**Who should use it:**
- Early adopters wanting to provide feedback
- Developers preparing integrations
- Technical evaluators
- **NOT** any production system

---

### Beta

**What it is:** Second stage of pre-release with feature-complete but not fully tested software.

**Characteristics:**
- All planned features implemented
- Known bugs still being fixed
- API mostly stable (but may still change)
- Documentation more complete
- Seeking wider testing feedback

**Version examples:**
```
1.0.0-beta
1.0.0-beta.1
1.0.0-beta.2
1.0.0-b1
```

**Typical beta expectations:**
```
Feature completeness:     90-100%
API stability:            Medium-High (changes possible but discouraged)
Bug count:                Medium (known issues being fixed)
Documentation:            Mostly complete
Performance:              Being optimized
Security review:          In progress
```

**Types of beta:**
- **Closed beta:** Limited to specific testers
- **Open beta:** Available to anyone who opts in
- **Public beta:** Widely available but marked as beta

**Who should use it:**
- Developers building against the new version
- Organizations planning upgrade paths
- Adventurous users willing to report bugs
- **Cautiously** in non-critical production (with rollback plan)

---

### Release Candidate (RC)

**What it is:** A version that could become the final release if no critical issues are found.

**Characteristics:**
- Feature complete
- All known critical bugs fixed
- API frozen (no changes expected)
- Undergoing final testing
- "If no blockers found, this becomes stable"

**Version examples:**
```
1.0.0-rc.1
1.0.0-rc.2
1.0.0-rc1
1.0.0-RC1
```

**Typical RC expectations:**
```
Feature completeness:     100%
API stability:            Frozen
Bug count:                Low (only critical bugs block release)
Documentation:            Complete
Performance:              Optimized
Security review:          Complete
```

**Multiple RCs:**
```
1.0.0-rc.1    First RC, testing begins
1.0.0-rc.2    Critical bug found in rc.1, fixed
1.0.0-rc.3    Another issue, fixed
1.0.0         No blockers in rc.3, released as stable
```

**Who should use it:**
- Final testing before production adoption
- Validation of upgrade paths
- Documentation and training preparation
- **Can be used** in staging/pre-production environments

---

### Stable / GA (General Availability)

**What it is:** The official, production-ready release.

**Characteristics:**
- Fully tested and supported
- Recommended for all users
- Backed by support commitments
- Security patches will be provided

**Version examples:**
```
1.0.0         Standard stable release
1.0.0-stable  Sometimes used for clarity (redundant)
1.0.0 GA      Marketing designation
```

**Aliases commonly used:**
- `latest` (Docker, npm)
- `stable` (some package managers)
- `release` (some systems)
- No suffix (SemVer convention)

---

## Specialized Release Types

### Canary Releases

**What it is:** Extremely cutting-edge releases deployed to a tiny subset of users.

**Origin:** Named after canaries used in coal mines to detect danger.

**Characteristics:**
- Newer than even nightly builds
- May be auto-deployed to small percentage of traffic
- Used to detect issues before wider rollout
- Often used in web services

**Examples:**
```
Chrome Canary    - Daily builds of Chrome
VS Code Insiders - Pre-release VS Code
Next.js canary   - Unreleased Next.js features
```

**Who should use it:**
- Users who want absolute latest features
- Developers debugging or contributing
- Risk-tolerant experimenters
- **NEVER** production systems

---

### Preview / Insider

**What it is:** Early access programs for upcoming releases.

**Characteristics:**
- More formal than canary
- Often requires opt-in or signup
- May include features not yet announced
- Feedback channel to developers

**Examples:**
```
Windows Insider Preview
VS Code Insiders
Azure Preview features
AWS Preview services
```

**Tiers (Microsoft example):**
```
Dev Channel     → Earliest builds (like alpha)
Beta Channel    → More stable previews
Release Preview → Almost final (like RC)
General Release → Stable
```

---

### LTS Preview

**What it is:** Pre-release of an upcoming LTS version.

**Characteristics:**
- Specifically targeting the next LTS
- Important for enterprises planning upgrades
- Longer pre-release period than regular releases

**Examples:**
```
Node.js 22.0.0-rc.1    (before 22 became LTS)
Ubuntu 24.04 beta      (before LTS release)
```

---

## Release Train Model

Some projects release on a fixed schedule regardless of feature completion.

### Chrome's Release Train

```
Timeline for Chrome 131:
Week 0:   Development branch cut
Week 1-4: Feature development
Week 5:   Beta release (131.0.6778.0 Beta)
Week 6-7: Beta testing, bug fixes
Week 8:   Stable release (131.0.6778.XX)

Next version: Chrome 132 follows same cadence
```

**Characteristics:**
- Fixed 4-6 week cycles
- Features that miss the train wait for next release
- Predictable release dates
- Rapid iteration

### Other Release Train Examples

| Project | Cycle | Notes |
|---------|-------|-------|
| Chrome | 4 weeks | Very rapid |
| Firefox | 4 weeks | Matches Chrome |
| Ubuntu | 6 months | April and October |
| Node.js | 6 months | Even versions become LTS |
| Java | 6 months | Every March and September |
| .NET | 12 months | November releases |

---

## Feature Flags vs Versioning

Modern alternative to version-based feature releases:

### Feature Flag Approach

```javascript
// Instead of version-gating:
if (version >= "2.0.0") {
  useNewFeature();
}

// Use feature flags:
if (featureFlags.newDashboard) {
  useNewFeature();
}
```

**Advantages:**
- Features can be toggled without deployment
- Gradual rollout possible
- Easy rollback
- A/B testing enabled

**Relationship to versioning:**
- Features ship in "stable" versions but disabled
- Flags enable features progressively
- Version numbers become less meaningful for features

---

## Version Progression Examples

### Library Release Cycle

```
0.9.0          Last pre-1.0 development
0.9.1          Bug fixes
1.0.0-alpha.1  First alpha of v1
1.0.0-alpha.2  More alpha testing
1.0.0-beta.1   Feature complete, beta testing
1.0.0-beta.2   Beta bug fixes
1.0.0-rc.1     Release candidate
1.0.0          Stable release! 🎉
1.0.1          Bug fix
1.1.0          New feature
1.1.1          Bug fix
2.0.0-alpha.1  Breaking changes planned...
```

### Rapid Development Cycle

```
0.1.0-dev      Initial development
0.1.0          First public release
0.2.0          More features
0.3.0          More features
...
0.15.0         Still adding features
1.0.0-beta.1   Preparing for stability
1.0.0          First stable release
```

### Hotfix During Pre-release

```
1.0.0          Current stable
1.1.0-alpha.1  New feature development
1.0.1          HOTFIX: Critical security patch to stable
1.1.0-alpha.2  Continue alpha (may include the fix)
```

---

## Pre-release in Package Managers

### npm (Node.js)

```json
{
  "dependencies": {
    "lodash": "^4.17.21",        // Stable only
    "next": "^15.0.0-canary.1",  // Includes pre-release
    "react": "19.0.0-rc.1"       // Exact pre-release
  }
}
```

**Behavior:**
- `^1.0.0` does NOT match `1.1.0-alpha.1`
- Pre-release must be explicitly specified
- `npm install pkg@next` installs latest pre-release tag

### pip (Python)

```
# Stable only (default)
pip install package

# Include pre-releases
pip install --pre package

# Specific pre-release
pip install package==1.0.0a1

# Version specifier with pre-release
pip install "package>=1.0.0a1"
```

**PEP 440 pre-release format:**
```
1.0.0a1       # Alpha 1
1.0.0b2       # Beta 2
1.0.0rc1      # Release candidate 1
1.0.0.dev1    # Dev release
```

### Maven (Java)

```xml
<!-- Stable version -->
<version>1.0.0</version>

<!-- Snapshot (development) -->
<version>1.0.0-SNAPSHOT</version>

<!-- Specific pre-release -->
<version>1.0.0-alpha-1</version>
```

---

## Communicating Release Status

### Version String Communication

| Version | Message |
|---------|---------|
| `1.0.0-alpha` | "Experimental, expect breakage" |
| `1.0.0-beta` | "Testing, probably works, bugs expected" |
| `1.0.0-rc.1` | "Almost ready, final testing" |
| `1.0.0` | "Production ready" |

### Documentation Best Practices

```markdown
## Installation

### Stable (Recommended)
npm install mypackage

### Beta (Help us test!)
npm install mypackage@beta

### Canary (Bleeding edge, may break)
npm install mypackage@canary
```

### Deprecation Warnings

```javascript
// In 1.5.0-beta
console.warn('DEPRECATED: oldFunction() will be removed in 2.0.0');

// In 2.0.0
// oldFunction is removed
```

---

## GPT Guidance

When users ask about pre-release versions:

1. **Identify the stage**: Determine if it's alpha, beta, RC, etc.
2. **Explain the risks**: Be clear about stability expectations
3. **Check context**: Is this for production or experimentation?
4. **Recommend alternatives**: If they need stability, suggest stable versions
5. **Explain the timeline**: Help them understand where in the lifecycle this is

### Common Questions

**Q: "Can I use a beta version in production?"**
A: Generally not recommended. Beta versions may have bugs and the API might still change. If you must, have a rollback plan and accept the risk. RC versions are safer for production testing.

**Q: "What's the difference between alpha and beta?"**
A: Alpha means features are incomplete and significant changes are expected. Beta means features are complete but bugs are still being found and fixed. Beta is more stable but neither is production-ready.

**Q: "How long until this RC becomes stable?"**
A: Typically 1-4 weeks if no critical bugs are found. Each new RC resets this clock. Check the project's release notes or roadmap for specific timelines.

**Q: "Should I test against RC versions?"**
A: Yes! Testing against RC versions helps catch issues before stable release and gives you a head start on any necessary changes. Don't deploy RC to production though.

**Q: "What does 'nightly' mean?"**
A: Nightly builds are automated snapshots of the latest code, often generated every night. They may be completely broken. Only use them if you're actively developing against or contributing to the project.
