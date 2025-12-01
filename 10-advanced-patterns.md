# Advanced Versioning Patterns

## Overview

This document covers advanced versioning topics including migration strategies, deprecation policies, edge cases, anti-patterns, and specialized tooling.

---

## Version Migration Strategies

### Planning a Major Version Migration

```
Migration Timeline:

Phase 1: Preparation (Months before)
├── Analyze breaking changes
├── Document migration guide
├── Create codemods if applicable
├── Set up side-by-side testing
└── Communicate timeline to users

Phase 2: Pre-release (Weeks before)
├── Release alpha/beta of new version
├── Encourage early adopter testing
├── Gather feedback and fix issues
├── Update migration documentation
└── Provide upgrade tooling

Phase 3: Release
├── Release new major version
├── Keep old version in maintenance
├── Provide support channels
├── Monitor adoption metrics
└── Address critical issues quickly

Phase 4: Transition
├── Continue old version security patches
├── Deprecation warnings in old version
├── Regular migration reminders
├── Consider extended support

Phase 5: End of Life
├── Final security patch for old version
├── Announce EOL date
├── Remove from active support
└── Archive documentation
```

### Migration Guides

**Good Migration Guide Structure:**

```markdown
# Migrating from v1 to v2

## Overview
Brief summary of major changes and why they were made.

## Breaking Changes

### Renamed API
- `oldFunction()` → `newFunction()`
- `OldClass` → `NewClass`

### Removed Features
- `deprecatedMethod()` - Use `newMethod()` instead
- Support for Node.js 14 removed

### Changed Behavior
- `getData()` now returns a Promise (was synchronous)

## Step-by-Step Migration

1. Update dependencies to v2
2. Run the codemod: `npx @mylib/codemod`
3. Address compiler/linter errors
4. Update configuration files
5. Run tests
6. Review deprecated API usage warnings

## Codemods

Automated transformations are available:

```bash
npx @mylib/codemods --transform rename-deprecated
```

## FAQ

**Q: Can I use v1 and v2 side by side?**
A: Yes, with aliased imports...
```

### Codemods (Automated Code Transformation)

```javascript
// Example jscodeshift codemod
module.exports = function(fileInfo, api) {
  const j = api.jscodeshift;
  const root = j(fileInfo.source);

  // Rename function calls
  root
    .find(j.CallExpression, {
      callee: { name: 'oldFunction' }
    })
    .forEach(path => {
      path.node.callee.name = 'newFunction';
    });

  return root.toSource();
};
```

**Popular codemod tools:**
- **jscodeshift** (JavaScript/TypeScript)
- **rector** (PHP)
- **2to3** (Python 2 to 3)
- **go fix** (Go)

---

## Deprecation Policies

### Deprecation Lifecycle

```
Announcement   →   Warning   →   Error   →   Removal
    │               │             │            │
    │               │             │            └─ Feature removed
    │               │             └─ Breaking (optional step)
    │               └─ Runtime/compile warnings
    └─ Documentation, changelog, blog
```

### Deprecation Warning Levels

**Level 1: Documentation Only**
```markdown
> **Deprecated:** `oldMethod()` is deprecated and will be
> removed in v3.0.0. Use `newMethod()` instead.
```

**Level 2: Runtime Warning**
```javascript
function oldMethod() {
  console.warn(
    'DEPRECATION WARNING: oldMethod() is deprecated and will be ' +
    'removed in v3.0.0. Use newMethod() instead.'
  );
  return newMethod();
}
```

**Level 3: Compile-time Warning**
```typescript
/** @deprecated Use newMethod() instead. Will be removed in v3.0.0. */
function oldMethod(): void {
  return newMethod();
}
```

**Level 4: Opt-in Failure**
```bash
# Environment variable to make deprecations fail
FAIL_ON_DEPRECATION=true npm test
```

### Deprecation Timeline Examples

**Conservative (Enterprise-friendly):**
```
v2.0: Feature A deprecated (warning)
v2.1: Warning promoted to console.error
v3.0: Feature A removed (1 year later)
```

**Aggressive (Fast-moving):**
```
v2.0: Feature A deprecated
v2.1: Feature A removed (next minor)
```

**Stripe-style (API):**
```
2024-01-01: Deprecation announced
2024-06-01: Requests get X-Stripe-Warning header
2025-01-01: Feature disabled for new accounts
2025-06-01: Feature disabled for all accounts
```

---

## Multi-Version Support

### Supporting Multiple Major Versions

```
Repository Structure:

Option 1: Branch-based
├── main (v3.x active development)
├── v2-maintenance (security fixes only)
└── v1-maintenance (critical security only)

Option 2: Monorepo
packages/
├── v1/
├── v2/
└── v3/
```

### Backport Automation

```yaml
# GitHub Action for backporting
name: Backport
on:
  pull_request:
    types: [closed, labeled]
jobs:
  backport:
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
    steps:
      - uses: tibdex/backport@v2
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          # Labels like "backport v2" trigger backport to v2 branch
```

### Version Matrix in CI

```yaml
# Test against multiple versions
jobs:
  test:
    strategy:
      matrix:
        node: [18, 20, 22]
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm test
```

---

## Versioning Anti-Patterns

### 1. Version Number Inflation

```
❌ Anti-pattern:
v1.0.0 → v2.0.0 → v3.0.0 → v4.0.0
(Major bump for minor changes to seem "active")

✓ Correct:
Version numbers reflect actual compatibility changes
```

### 2. Perpetual 0.x

```
❌ Anti-pattern:
5 years in production, millions of users, still at v0.45.0
"We're not ready for 1.0 yet"

✓ Correct:
If you have production users, consider 1.0.0
0.x signals instability that may not exist
```

### 3. Marketing Versions Masquerading as SemVer

```
❌ Anti-pattern:
v10.0.0 → v11.0.0 (no breaking changes, just new year)
"We do major versions annually"

✓ Correct:
Either use CalVer (2024.0.0) or true SemVer
Don't confuse users about compatibility
```

### 4. Breaking Changes in Patch Releases

```
❌ Anti-pattern:
v1.2.3 → v1.2.4 (removes deprecated function)
"It was already deprecated, so it's a patch"

✓ Correct:
Removal is always MAJOR, regardless of deprecation status
```

### 5. Unnecessarily Tight Version Constraints

```
❌ Anti-pattern:
dependencies: {
  "lodash": "4.17.21"  // Exact version, no flexibility
}

✓ Correct:
dependencies: {
  "lodash": "^4.17.21"  // Allows compatible updates
}
```

### 6. Never Removing Old Versions

```
❌ Anti-pattern:
Supporting v1, v2, v3, v4, v5 all simultaneously
"Someone might still need v1"

✓ Correct:
Clear EOL policy, maximum 2-3 versions supported
Technical debt and security risk otherwise
```

### 7. Version Pinning Without Updates

```
❌ Anti-pattern:
Pinned to specific version in 2020
Never updated, now has known CVEs

✓ Correct:
Pin versions but have automated update process
Dependabot, Renovate, or manual review schedule
```

---

## Edge Cases and Gotchas

### Pre-release Sorting Edge Cases

```
Standard precedence:
1.0.0-alpha < 1.0.0-alpha.1 < 1.0.0-beta < 1.0.0

Edge cases:
1.0.0-1 < 1.0.0-2 < 1.0.0-10     ✓ Numeric comparison
1.0.0-a < 1.0.0-b < 1.0.0-z       ✓ Lexical comparison
1.0.0-1 < 1.0.0-a                 ✓ Numeric < non-numeric

Gotcha:
"1.0.0-alpha2" vs "1.0.0-alpha10"
- Lexically: alpha10 < alpha2 (1 < 2)
- Use "1.0.0-alpha.2" and "1.0.0-alpha.10" for correct sorting
```

### Version String Parsing

```javascript
// Parsing challenges
"v1.0.0"       // Has 'v' prefix
"1.0.0-beta1"  // Non-standard pre-release
"1.0.0.0"      // Four components
"1.0"          // Missing patch
"1"            // Missing minor and patch

// Normalization needed
"1.0" → "1.0.0"
"v1.0.0" → "1.0.0"
```

### Epoch Versions

Some systems use epochs for incompatible versioning resets:

```
Debian packages:
epoch:upstream-version-debian-revision

Example:
0:1.2.3-1     → Normal
1:1.0.0-1     → Epoch 1, resets version (1:1.0.0 > 0:999.0.0)

Used when upstream changes versioning scheme entirely
```

### Unicode in Versions

```
Generally avoid:
- Unicode characters in versions
- Emoji versions (yes, some have tried)
- Non-ASCII characters

Stick to:
- ASCII alphanumerics
- Dots, hyphens
- Standard pre-release identifiers
```

---

## Security and Versioning

### CVE and Version Correlation

```
CVE-2024-12345:
├── Affected: 1.0.0 - 2.3.4
├── Fixed in: 2.3.5, 1.9.1 (backport)
└── CVSS Score: 9.8 (Critical)

Version checking:
if version >= "1.0.0" and version < "2.3.5":
    if not (version >= "1.9.1" and version < "2.0.0"):
        VULNERABLE
```

### Zero-Day Patch Releases

```
Timeline:
Day 0: Vulnerability disclosed/discovered
Day 0: Begin fix development
Day 1: Fix tested and reviewed
Day 1: Emergency release v2.3.5
Day 1: Security advisory published
Day 2: Backport to v1.x released (v1.9.1)
```

**Version naming for security patches:**
```
Normal:     2.3.4 → 2.3.5
Immediate:  2.3.4 → 2.3.5 (same day)
Out-of-band: 2.3.4 → 2.3.4.1 (some systems)
```

### Version Scanning Tools

```bash
# npm audit
npm audit
npm audit fix

# Snyk
snyk test
snyk monitor

# OWASP Dependency Check
dependency-check --project myproject --scan .

# pip-audit (Python)
pip-audit

# cargo-audit (Rust)
cargo audit
```

---

## Version Comparison Libraries

### JavaScript

```javascript
// semver (npm)
const semver = require('semver');

semver.valid('1.2.3');              // '1.2.3'
semver.gt('1.2.3', '1.2.0');        // true
semver.satisfies('1.2.3', '^1.0.0'); // true
semver.coerce('v1.2');              // '1.2.0'
semver.inc('1.2.3', 'minor');       // '1.3.0'
```

### Python

```python
# packaging (official)
from packaging import version

version.parse("1.2.3") < version.parse("2.0.0")  # True
version.parse("1.0.0a1") < version.parse("1.0.0")  # True

# semver
import semver

semver.compare("1.2.3", "2.0.0")  # -1
semver.VersionInfo.parse("1.2.3")
```

### Go

```go
import "golang.org/x/mod/semver"

semver.Compare("v1.2.3", "v2.0.0")  // -1
semver.IsValid("v1.2.3")            // true
semver.Major("v1.2.3")              // "v1"
```

### Rust

```rust
use semver::{Version, VersionReq};

let version = Version::parse("1.2.3").unwrap();
let req = VersionReq::parse(">=1.0.0, <2.0.0").unwrap();
assert!(req.matches(&version));
```

---

## Version Tooling Ecosystem

### Version Bumping

| Tool | Language | Features |
|------|----------|----------|
| npm version | Node.js | Built-in, simple |
| poetry version | Python | Poetry projects |
| cargo release | Rust | Full release workflow |
| standard-version | Node.js | Conventional commits |
| semantic-release | Node.js | Fully automated |
| bump2version | Python | Config-driven |

### Changelog Generation

| Tool | Input | Output |
|------|-------|--------|
| conventional-changelog | Commits | CHANGELOG.md |
| auto-changelog | Commits | CHANGELOG.md |
| github-changelog-generator | PRs/Issues | CHANGELOG.md |
| release-notes-generator | Commits | Release notes |

### Release Automation

| Tool | Scope | Key Feature |
|------|-------|-------------|
| semantic-release | Full | Completely automated |
| release-please | Full | PR-based releases |
| release-it | Configurable | Interactive + automated |
| goreleaser | Go | Cross-compilation + release |
| electron-builder | Electron | Multi-platform builds |

---

## Feature Detection vs Version Detection

### Version Detection (Less Preferred)

```javascript
// Brittle - assumes specific version behavior
if (nodeVersion >= '18.0.0') {
  useNewAPI();
} else {
  useLegacyAPI();
}
```

### Feature Detection (Preferred)

```javascript
// Robust - checks for actual capability
if (typeof globalThis.fetch !== 'undefined') {
  useFetch();
} else {
  usePolyfill();
}

// Or with explicit feature flags
if (process.features?.inspector) {
  useInspector();
}
```

### When Version Detection is Appropriate

```
✓ Known bugs in specific versions
✓ Security patches requiring minimum version
✓ Documentation/messaging purposes
✓ Compatibility matrices

✗ Feature availability (use detection)
✗ API differences (use detection)
```

---

## Capability-Based Systems

Alternative to versioning: capability negotiation.

```javascript
// Client requests capabilities
GET /api/users HTTP/1.1
Prefer: return=minimal, respond-async

// Server responds with used capabilities
HTTP/1.1 200 OK
Preference-Applied: return=minimal

// Feature flags in response
{
  "data": [...],
  "_capabilities": ["pagination", "filtering", "async"]
}
```

**Advantages:**
- Graceful degradation
- No version number inflation
- Fine-grained control

**Disadvantages:**
- More complex implementation
- Harder to document
- Testing complexity

---

## Version Governance

### For Open Source Projects

```markdown
## Versioning Policy

This project follows [Semantic Versioning 2.0.0](https://semver.org/).

### Release Schedule
- Patch releases: As needed for bug fixes
- Minor releases: Monthly
- Major releases: Annually (if needed)

### Support Policy
- Current major: Full support
- Previous major: Security fixes for 12 months
- Older versions: No support

### Breaking Change Policy
- Breaking changes require RFC discussion
- Minimum 3-month deprecation period
- Migration guide required
```

### For Enterprise Software

```markdown
## Version Support Matrix

| Version | Release Date | End of Support | Extended Support |
|---------|--------------|----------------|------------------|
| 5.x     | 2024-01      | 2027-01        | 2029-01          |
| 4.x     | 2022-01      | 2025-01        | 2027-01          |
| 3.x     | 2020-01      | 2023-01        | EOL              |

### Upgrade Policy
- Customers must upgrade within 18 months of new major release
- Security patches provided for supported versions only
- Custom extended support available (contact sales)
```

---

## GPT Guidance

When users ask about advanced versioning:

1. **Assess the complexity**: Is this a simple question or an edge case?
2. **Consider the context**: Enterprise vs startup, library vs application
3. **Provide actionable advice**: Tools, timelines, checklists
4. **Warn about anti-patterns**: Help them avoid common mistakes
5. **Reference standards**: SemVer spec, ecosystem conventions

### Common Questions

**Q: "How do I deprecate a feature properly?"**
A: Start with documentation, add runtime warnings, give at least one major version cycle (or 6+ months), provide migration guide, and only remove in a new major version. Use the deprecation header if it's an API.

**Q: "How long should I support old versions?"**
A: For libraries: 1-2 major versions (12-24 months). For enterprise software: often 3-5 years. For consumer apps: usually only current version. Define and communicate your policy clearly.

**Q: "Should I use SemVer or CalVer?"**
A: Use SemVer for libraries and APIs where compatibility matters. Use CalVer for applications, services, or time-based releases. Some projects use hybrids (CalVer major, SemVer minor/patch).

**Q: "How do I handle a breaking change I didn't realize was breaking?"**
A: If already released: issue a patch reverting or fixing it, then do a proper major bump. If caught in pre-release: fix before stable. Always communicate clearly in changelog and consider a post-mortem.

**Q: "What's the best practice for version-controlled configuration files?"**
A: Include a schema version (`version: 2`) at the top. On load, check version and migrate if needed. Document all versions. Consider using semantic versioning for the schema itself.

**Q: "How do I version a database schema?"**
A: Use migration tools (Flyway, Liquibase, Alembic) with sequential version numbers. Track applied migrations in a metadata table. Never modify applied migrations; create new ones. Consider schema version in application config.
