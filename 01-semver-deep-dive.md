# Semantic Versioning (SemVer) - Deep Dive

## Overview

Semantic Versioning (SemVer) is a versioning specification that communicates the nature of changes through version numbers. It is the most widely adopted versioning scheme in modern software development.

**Official Specification:** semver.org (SemVer 2.0.0)

---

## The SemVer Format

```
MAJOR.MINOR.PATCH[-PRERELEASE][+BUILD]

Components:
┌─────────────────────────────────────────────────────────┐
│  2  .  3  .  1   -  beta.2   +  build.456.sha.abc123   │
│  │     │     │        │              │                  │
│  │     │     │        │              └── Build metadata │
│  │     │     │        └── Pre-release identifier        │
│  │     │     └── Patch version                          │
│  │     └── Minor version                                │
│  └── Major version                                      │
└─────────────────────────────────────────────────────────┘
```

---

## Core Version Numbers

### MAJOR Version

**Increment when:** You make incompatible API changes (breaking changes)

**What constitutes a breaking change:**
- Removing a public function, method, class, or module
- Changing a function's signature (parameters, return type)
- Changing default behavior that existing code relies on
- Renaming public APIs
- Removing or renaming configuration options
- Changing data formats in incompatible ways
- Dropping support for a platform, runtime, or dependency

**Examples:**
```
1.9.5 → 2.0.0  Breaking API change
2.3.1 → 3.0.0  Major architectural overhaul
0.9.9 → 1.0.0  First stable public API
```

**Key insight:** MAJOR version bumps don't require "huge" changes. A single removed function is enough. The number communicates compatibility, not scope.

### MINOR Version

**Increment when:** You add functionality in a backward compatible manner

**What qualifies:**
- Adding new public functions, methods, or classes
- Adding new optional parameters (with defaults)
- Adding new configuration options
- Adding new features that don't change existing behavior
- Deprecating (not removing) existing functionality
- Adding new supported platforms or environments

**Examples:**
```
2.1.0 → 2.2.0  New feature added
2.2.0 → 2.3.0  New API endpoint
2.5.9 → 2.6.0  Performance improvements + new option
```

**Key insight:** Deprecation is a MINOR change. Removal is a MAJOR change.

### PATCH Version

**Increment when:** You make backward compatible bug fixes

**What qualifies:**
- Bug fixes
- Security patches
- Documentation fixes (if version reflects docs)
- Internal refactoring that doesn't change behavior
- Performance improvements (that don't change API)
- Dependency updates (that don't affect your API)

**Examples:**
```
2.3.0 → 2.3.1  Bug fix
2.3.1 → 2.3.2  Security patch
2.3.2 → 2.3.3  Typo fix in error message
```

**Key insight:** If you're unsure whether something is a PATCH or MINOR, ask: "Does this add new capability?" If yes, it's MINOR.

---

## Pre-release Versions

Pre-release versions indicate unstable releases that may not satisfy compatibility requirements.

### Format

```
MAJOR.MINOR.PATCH-PRERELEASE

Where PRERELEASE is:
- Dot-separated identifiers
- Identifiers can be alphanumeric and hyphens
- Numeric identifiers must not have leading zeros
```

### Common Patterns

```
1.0.0-alpha          First alpha release
1.0.0-alpha.1        Alpha with sequence number
1.0.0-alpha.2        Second alpha iteration
1.0.0-beta           First beta release
1.0.0-beta.1         Beta with sequence number
1.0.0-rc.1           Release candidate 1
1.0.0-rc.2           Release candidate 2
1.0.0                Stable release
```

### Pre-release Precedence

Pre-releases have lower precedence than the associated normal version:

```
1.0.0-alpha < 1.0.0-alpha.1 < 1.0.0-alpha.beta < 1.0.0-beta < 1.0.0-beta.2 < 1.0.0-beta.11 < 1.0.0-rc.1 < 1.0.0
```

**Sorting rules:**
1. Identifiers consisting of only digits are compared numerically
2. Identifiers with letters or hyphens are compared lexically (ASCII order)
3. Numeric identifiers have lower precedence than non-numeric
4. A larger set of fields has higher precedence (if all preceding are equal)

**Example comparisons:**
```
1.0.0-alpha < 1.0.0-alpha.1     (more fields = higher)
1.0.0-alpha.1 < 1.0.0-alpha.2   (numeric comparison)
1.0.0-1 < 1.0.0-2 < 1.0.0-11    (numeric: 1 < 2 < 11)
1.0.0-a < 1.0.0-b < 1.0.0-z     (lexical: a < b < z)
1.0.0-1 < 1.0.0-a               (numeric < non-numeric)
```

---

## Build Metadata

Build metadata provides additional information but is **ignored in version precedence**.

### Format

```
MAJOR.MINOR.PATCH+BUILD
MAJOR.MINOR.PATCH-PRERELEASE+BUILD

Where BUILD is:
- Dot-separated identifiers
- Identifiers can be alphanumeric and hyphens
```

### Common Patterns

```
1.0.0+build.123              Build number
1.0.0+20250115               Build date
1.0.0+sha.abc123def          Git commit SHA
1.0.0+build.123.sha.abc      Combined metadata
1.0.0-alpha+build.456        Pre-release with build info
```

### Key Insight

Build metadata is for informational purposes only:
```
1.0.0+build.1 == 1.0.0+build.2   (same precedence)
1.0.0+abc == 1.0.0+xyz           (same precedence)
1.0.0 == 1.0.0+build.999         (same precedence)
```

**Use cases:**
- Traceability back to source control
- CI/CD pipeline identification
- Debug information
- Environment indicators

---

## Version Precedence (Sorting Algorithm)

SemVer defines a precise algorithm for comparing versions:

### Step-by-Step Comparison

```
Given versions A and B:

1. Compare MAJOR
   - If different, higher MAJOR wins

2. Compare MINOR (if MAJOR equal)
   - If different, higher MINOR wins

3. Compare PATCH (if MINOR equal)
   - If different, higher PATCH wins

4. Compare PRE-RELEASE (if PATCH equal)
   - Version without pre-release > version with pre-release
   - If both have pre-release, compare identifiers left to right:
     a. Both numeric: numeric comparison
     b. Both non-numeric: ASCII comparison
     c. One numeric, one not: numeric < non-numeric
     d. Different identifier count: more identifiers > fewer

5. BUILD METADATA is IGNORED in precedence
```

### Sorted Examples

```
Lowest → Highest:

0.0.1
0.1.0
0.1.1
1.0.0-alpha
1.0.0-alpha.1
1.0.0-alpha.2
1.0.0-alpha.beta
1.0.0-beta
1.0.0-beta.2
1.0.0-beta.11
1.0.0-rc.1
1.0.0
1.0.1
1.1.0
2.0.0
```

---

## 0.x.y Versions (Initial Development)

Version 0.x.y has special semantics: **anything may change at any time**.

### What 0.x.y Means

```
0.1.0  → Initial development, API unstable
0.2.0  → Still unstable, anything can break
0.99.0 → Still technically unstable
1.0.0  → First stable public API
```

**The SemVer spec states:**
> Major version zero (0.y.z) is for initial development. Anything MAY change at any time. The public API SHOULD NOT be considered stable.

### Practical Implications

- **0.x.y → 0.x.z**: Any change is allowed, even breaking
- **0.x.y → 0.(x+1).0**: Typically indicates breaking changes, but not required
- **0.x.y → 1.0.0**: Declares the public API stable

### When to Move to 1.0.0

Consider releasing 1.0.0 when:
- Your software is being used in production
- Your API is stable and you're confident in it
- You have a plan for maintaining backward compatibility
- Breaking changes would have real consequences for users

**Anti-pattern:** Staying at 0.x.y indefinitely to "avoid commitment" while having many production users. This abuses the 0.x.y semantics.

---

## Common SemVer Violations and Anti-patterns

### 1. Breaking Changes in MINOR/PATCH

```
❌ 2.3.1 → 2.3.2 removes a function
❌ 2.3.1 → 2.4.0 changes parameter types incompatibly

✓ These should be 3.0.0
```

### 2. Version Number Inflation

```
❌ Bumping MAJOR for every release to seem "active"
❌ Using MAJOR as a marketing version (Chrome-style)

✓ MAJOR should only bump for breaking changes
```

### 3. Pre-release Abuse

```
❌ 1.0.0-beta forever (perpetual beta)
❌ Using pre-release to avoid 1.0.0 commitment while shipping to production

✓ Pre-release should be temporary, leading to a stable release
```

### 4. Breaking Changes Without MAJOR Bump

```
❌ "It's just a small breaking change"
❌ "Only 2 users use that function anyway"

✓ Any breaking change = MAJOR bump, regardless of impact size
```

### 5. Confusing Marketing and Technical Versions

```
❌ Mixing marketing decisions ("we want 3.0 for the conference")
   with SemVer semantics

✓ If following SemVer, version numbers reflect compatibility, not marketing
```

---

## When SemVer Doesn't Apply

SemVer is not universally appropriate. It doesn't apply well to:

### 1. Products Without Public APIs

Consumer applications (games, desktop apps) often use marketing versions:
```
Photoshop 2024
Windows 11
macOS Sequoia
```

### 2. Services and Internal Tools

Internal services may version differently:
```
service-20250115
internal-build-4532
```

### 3. Rapidly Changing Experimental Software

Some projects intentionally avoid SemVer during rapid development:
```
0.0.1, 0.0.2, 0.0.3, ... (fast iteration)
```

### 4. Hardware-Tied Software

Firmware and embedded systems often use custom schemes:
```
firmware-1.2.3-rev4
```

---

## Implementing SemVer in Your Project

### Checklist Before Releasing 1.0.0

- [ ] Public API is defined and documented
- [ ] You're confident the API is stable
- [ ] You have a deprecation strategy
- [ ] You're prepared to maintain backward compatibility
- [ ] You have a changelog process

### Making a Release Decision

```
What changed?                              → Version bump
─────────────────────────────────────────────────────────
Removed/renamed public API                 → MAJOR
Changed behavior breaking existing code    → MAJOR
Dropped platform/runtime support           → MAJOR

Added new feature/API                      → MINOR
Deprecated something (still works)         → MINOR
Added optional parameter                   → MINOR

Fixed a bug                                → PATCH
Security fix                               → PATCH
Documentation update                       → PATCH
Internal refactoring                       → PATCH
```

### Tools for SemVer

**Node.js/npm:**
- `npm version major|minor|patch` - Bump version in package.json
- `semver` package - Parse and compare versions
- `semantic-release` - Automated version management

**Python:**
- `bumpversion` / `bump2version` - Version bumping
- `packaging` - Version parsing and comparison
- `python-semantic-release` - Automated releases

**General:**
- `git tag -a v1.0.0` - Tag releases in Git
- Conventional Commits - Commit message format for automated versioning

---

## Version Ranges and Compatibility

Different package managers interpret SemVer ranges differently. Common patterns:

### Caret (^) - Compatible with version

```
^1.2.3 := >=1.2.3 <2.0.0    (npm)
         Allows MINOR and PATCH updates

^0.2.3 := >=0.2.3 <0.3.0    (npm, 0.x special case)
         Only allows PATCH updates for 0.x

^0.0.3 := >=0.0.3 <0.0.4    (npm, 0.0.x special case)
         Only allows this exact version
```

### Tilde (~) - Approximately equivalent

```
~1.2.3 := >=1.2.3 <1.3.0
         Allows PATCH updates only
```

### Comparison Operators

```
>1.2.3    Greater than 1.2.3
>=1.2.3   Greater than or equal
<1.2.3    Less than
<=1.2.3   Less than or equal
=1.2.3    Exactly 1.2.3 (some systems)
1.2.3     Exactly 1.2.3 (some systems)
```

See **05-package-managers.md** for ecosystem-specific details.

---

## GPT Guidance

When users ask about SemVer:

1. **Explain the format clearly**, breaking down each component
2. **Emphasize the meaning**: Versions communicate compatibility, not importance
3. **Watch for 0.x.y**: Remind users this indicates unstable API
4. **Check for pre-release suffixes**: These are not production-ready
5. **Advise on version bumping**: Help users choose the right bump type
6. **Correct misconceptions**: MAJOR doesn't mean "big changes"

### Common Questions

**Q: "What's the difference between 2.0.0 and 1.9.0?"**
A: 2.0.0 indicates a breaking change from 1.x. Code written for 1.9.0 may not work with 2.0.0 without modifications.

**Q: "Should I use ^1.2.3 or ~1.2.3?"**
A: `^1.2.3` is generally preferred for libraries (allows feature updates). `~1.2.3` is safer if you want only bug fixes.

**Q: "Why is this library still at 0.x?"**
A: The maintainers are signaling the API may change. Be cautious about using it in production, or pin to an exact version.
