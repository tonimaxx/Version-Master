# LTS, Support Cycles & End of Life

## Overview

Long-Term Support (LTS) versions and support cycles determine how long software receives updates, what kind of updates, and when you should upgrade. Understanding these cycles is crucial for maintaining secure, stable production systems.

---

## The Support Lifecycle

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          SUPPORT LIFECYCLE                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   ACTIVE           MAINTENANCE        EXTENDED          END OF LIFE     │
│   DEVELOPMENT      MODE               SUPPORT           (EOL)           │
│                                       (paid/optional)                    │
│   ┌──────────┐     ┌──────────┐      ┌──────────┐      ┌──────────┐    │
│   │ Features │     │ Security │      │ Critical │      │    No    │    │
│   │ Bug fixes│     │ Critical │      │ Security │      │ Support  │    │
│   │ Security │     │ bugs     │      │   only   │      │          │    │
│   └──────────┘     └──────────┘      └──────────┘      └──────────┘    │
│                                                                          │
│   ◄─────────────────────────────────────────────────────────────────►   │
│   Release                                                    EOL Date    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Support Phases Explained

### Active Development / Active LTS

**What you get:**
- New features (in Current, not always in LTS)
- Bug fixes (all priority levels)
- Security patches
- Performance improvements
- Dependency updates

**Duration:** Varies by project (typically 6-18 months)

**Recommended for:** All users; production systems

### Maintenance Mode

**What you get:**
- Security patches
- Critical bug fixes only
- No new features
- Minimal changes to ensure stability

**Duration:** Varies by project (typically 12-24 months)

**Recommended for:** Systems that can't upgrade yet; stable deployments

### Extended Support (ESM/ELS)

**What you get:**
- Critical security patches
- Sometimes available only through paid support contracts
- Vendor-specific (Red Hat, Ubuntu, Oracle, etc.)

**Duration:** Varies (can extend total support to 10+ years)

**Recommended for:** Legacy systems with regulatory requirements; enterprises

### End of Life (EOL)

**What you get:**
- Nothing. No updates of any kind.
- Known vulnerabilities will not be patched
- May stop working as dependencies evolve

**Action required:** Upgrade immediately to a supported version

---

## LTS vs Current Releases

### LTS (Long-Term Support)

```
Characteristics:
├── Stable API (minimal changes)
├── Long support window (2-5+ years)
├── Security patches guaranteed
├── Bug fixes backported
├── Recommended for production
└── Conservative dependency updates
```

### Current / Latest / STS (Short-Term Support)

```
Characteristics:
├── Latest features
├── Short support window (6-12 months)
├── Updates only until next version
├── API may evolve more rapidly
├── Recommended for development/experimentation
└── Latest dependency versions
```

### Decision Matrix

| Scenario | Recommendation |
|----------|----------------|
| Production server | LTS |
| Business-critical application | LTS |
| Learning/experimenting | Current |
| Need latest feature | Current |
| Enterprise/compliance requirements | LTS |
| Library development | Test on both |
| Startup MVP | LTS (stability) |
| Side project | Your preference |

---

## Odd/Even Version Patterns

Some projects use odd/even major version numbers to distinguish release types.

### Node.js Pattern

```
Node.js Versioning:

Even versions (18, 20, 22, 24)  →  LTS candidates
Odd versions (17, 19, 21, 23)   →  Current only (short-lived)

Timeline:
───────────────────────────────────────────────────────────────►
        │          │           │           │
     v20.0.0    v21.0.0     v22.0.0     v23.0.0
     (LTS)      (Current)   (LTS)       (Current)
     30 months  8 months    30 months   8 months
```

**Why this pattern:**
- Even versions get long-term commitment
- Odd versions are "experimental" with latest features
- Users know immediately from the number what to expect

### Linux Kernel (Partial)

Historically, Linux used odd/even for development vs stable:
```
2.4.x  → Stable
2.5.x  → Development
2.6.x  → Stable
```
This pattern was eventually abandoned for a different model.

### Other Projects

- **GNOME:** Traditionally used odd/even (now changed)
- **GTK:** Follows GNOME's pattern
- **Some corporate software:** Even = stable releases

---

## Ecosystem-Specific Support Timelines

### Node.js

```
┌──────────┬────────────────┬───────────────────┬──────────────┐
│ Version  │ Release Date   │ Active LTS Start  │ EOL Date     │
├──────────┼────────────────┼───────────────────┼──────────────┤
│ Node 18  │ April 2022     │ October 2022      │ April 2025   │
│ Node 20  │ April 2023     │ October 2023      │ April 2026   │
│ Node 22  │ April 2024     │ October 2024      │ April 2027   │
│ Node 24  │ April 2025     │ October 2025      │ April 2028   │
└──────────┴────────────────┴───────────────────┴──────────────┘

Phases:
- Current: 6 months (April → October)
- Active LTS: 12 months
- Maintenance LTS: 18 months
- Total: ~30 months
```

### Python

```
┌──────────┬────────────────┬──────────────────┐
│ Version  │ Release Date   │ EOL Date         │
├──────────┼────────────────┼──────────────────┤
│ Python 3.9  │ October 2020  │ October 2025  │
│ Python 3.10 │ October 2021  │ October 2026  │
│ Python 3.11 │ October 2022  │ October 2027  │
│ Python 3.12 │ October 2023  │ October 2028  │
│ Python 3.13 │ October 2024  │ October 2029  │
└──────────┴────────────────┴──────────────────┘

Support period: 5 years per version
- First 2 years: Full support (bugs + security)
- Last 3 years: Security fixes only
```

### Java / OpenJDK

```
┌──────────┬────────────────┬──────────────────┬──────────────┐
│ Version  │ Type           │ Release Date     │ Oracle EOL   │
├──────────┼────────────────┼──────────────────┼──────────────┤
│ Java 8   │ LTS            │ March 2014       │ 2030+ (ext)  │
│ Java 11  │ LTS            │ September 2018   │ 2032 (ext)   │
│ Java 17  │ LTS            │ September 2021   │ 2029+        │
│ Java 21  │ LTS            │ September 2023   │ 2031+        │
│ Java 22  │ Non-LTS        │ March 2024       │ Sept 2024    │
│ Java 23  │ Non-LTS        │ September 2024   │ March 2025   │
└──────────┴────────────────┴──────────────────┴──────────────┘

Pattern:
- LTS every 2 years (8, 11, 17, 21, 25...)
- Non-LTS every 6 months
- Non-LTS supported for 6 months only
- LTS supported for 8+ years (varies by vendor)
```

**Note:** Different JDK vendors (Oracle, Amazon Corretto, Adoptium, Red Hat) have different support timelines.

### .NET

```
┌──────────┬────────────────┬──────────────────┬──────────────┐
│ Version  │ Type           │ Release Date     │ EOL Date     │
├──────────┼────────────────┼──────────────────┼──────────────┤
│ .NET 6   │ LTS            │ November 2021    │ November 2024│
│ .NET 7   │ STS            │ November 2022    │ May 2024     │
│ .NET 8   │ LTS            │ November 2023    │ November 2026│
│ .NET 9   │ STS            │ November 2024    │ May 2026     │
│ .NET 10  │ LTS            │ November 2025    │ November 2028│
└──────────┴────────────────┴──────────────────┴──────────────┘

Pattern:
- Even versions = LTS (3 years support)
- Odd versions = STS (18 months support)
- Annual releases in November
```

### Ubuntu

```
┌───────────┬────────────────┬──────────────────┬──────────────┐
│ Version   │ Type           │ Release Date     │ Standard EOL │
├───────────┼────────────────┼──────────────────┼──────────────┤
│ 20.04 LTS │ LTS            │ April 2020       │ April 2025   │
│ 22.04 LTS │ LTS            │ April 2022       │ April 2027   │
│ 23.04     │ Interim        │ April 2023       │ January 2024 │
│ 23.10     │ Interim        │ October 2023     │ July 2024    │
│ 24.04 LTS │ LTS            │ April 2024       │ April 2029   │
│ 24.10     │ Interim        │ October 2024     │ July 2025    │
└───────────┴────────────────┴──────────────────┴──────────────┘

Support tiers:
- LTS: 5 years standard, 10 years with ESM (Extended Security Maintenance)
- Interim: 9 months

Pattern:
- LTS in April of even years (20.04, 22.04, 24.04)
- Interim releases every 6 months
```

### Red Hat Enterprise Linux (RHEL)

```
┌──────────┬────────────────┬──────────────────┬──────────────┐
│ Version  │ Release Date   │ Full Support     │ Maint. EOL   │
├──────────┼────────────────┼──────────────────┼──────────────┤
│ RHEL 7   │ June 2014      │ August 2019      │ June 2024    │
│ RHEL 8   │ May 2019       │ May 2024         │ May 2029     │
│ RHEL 9   │ May 2022       │ May 2027         │ May 2032     │
└──────────┴────────────────┴──────────────────┴──────────────┘

Lifecycle: 10 years total
- Full Support: 5 years
- Maintenance Support: 5 years
- Extended Life Cycle Support (ELS): Additional 4 years (paid)
```

---

## Backporting

Backporting is the process of taking a fix from a newer version and applying it to an older, supported version.

### What Gets Backported

```
Priority for backporting:
├── Critical security vulnerabilities     ✓ Always
├── High-severity bugs                    ✓ Usually
├── Data corruption issues                ✓ Usually
├── Performance regressions               ~ Sometimes
├── Minor bugs                            ✗ Rarely
├── New features                          ✗ Almost never
└── API changes                           ✗ Never
```

### Backporting Example

```
Timeline:
─────────────────────────────────────────────────────────►

v1.0.0 ─── v1.0.1 ─── v1.0.2 ─── v1.0.3 (LTS branch)
         │
         └───────────────────────────── Security fix backported
                                        from v2.0
v2.0.0 ─── v2.0.1 ─── v2.1.0 (Current branch)
         │
         └── Original security fix here
```

### Cherry-picking

The git operation used for backporting:
```bash
# On LTS branch
git checkout release-1.0
git cherry-pick abc123  # Commit from main/v2.0
# May require conflict resolution
git push
```

---

## Extended Support Programs

### Ubuntu ESM (Extended Security Maintenance)

```
Standard support: 5 years
ESM support:      +5 years (10 years total)

ESM provides:
- Kernel security patches
- Critical infrastructure packages
- Available through Ubuntu Pro (free for personal use)
```

### Red Hat Extended Life Cycle Support (ELS)

```
Standard support: 10 years
ELS support:      +4 years (14 years total, paid)

ELS provides:
- Critical security fixes
- Selected high-impact bug fixes
- Technical support
```

### Oracle Java Extended Support

```
Premier Support: 5 years
Extended Support: +3 years
Sustaining Support: Indefinite (limited, paid)
```

---

## EOL Planning and Migration

### EOL Checklist

```
When a version approaches EOL:

□ 12 months before:
  ├── Identify upgrade target version
  ├── Review breaking changes
  ├── Begin testing on new version
  └── Plan resource allocation

□ 6 months before:
  ├── Start migration in non-production
  ├── Update dependencies
  ├── Train team on changes
  └── Document migration steps

□ 3 months before:
  ├── Complete staging environment migration
  ├── Run full test suite
  ├── Prepare rollback plan
  └── Schedule production migration

□ EOL date:
  ├── Production should be migrated
  ├── Monitor for issues
  └── Remove old version infrastructure
```

### Handling EOL Urgently

If you're already on an EOL version:

```
Immediate actions:
1. Assess security exposure
2. Implement compensating controls (WAF, monitoring)
3. Prioritize upgrade in sprint planning
4. Consider extended support if available

Risk assessment:
- Internet-facing? → Critical priority
- Contains sensitive data? → Critical priority
- Air-gapped internal system? → High priority
- Development only? → Medium priority
```

---

## Version Support Lookup Resources

### Official Sources

| Ecosystem | Support Info URL |
|-----------|------------------|
| Node.js | nodejs.org/en/about/releases |
| Python | devguide.python.org/versions |
| Java | oracle.com/java/technologies/java-se-support-roadmap.html |
| .NET | dotnet.microsoft.com/platform/support/policy |
| Ubuntu | ubuntu.com/about/release-cycle |
| RHEL | access.redhat.com/support/policy/updates/errata |

### Community Resources

| Resource | URL |
|----------|-----|
| endoflife.date | endoflife.date (aggregated EOL info) |
| Release Monitoring | release-monitoring.org |
| Snyk Advisor | snyk.io/advisor (includes EOL warnings) |

---

## Security Implications of EOL

### CVE (Common Vulnerabilities and Exposures)

```
EOL version + New CVE discovered = No patch available

Example scenario:
- You run Node.js 16 (EOL April 2024)
- CVE-2024-XXXXX discovered in August 2024
- Node.js 18, 20, 22 receive patches
- Node.js 16 does NOT receive a patch
- Your system is permanently vulnerable
```

### Compliance Implications

Many security frameworks require supported software:

- **PCI DSS:** Systems must have vendor security patches applied
- **SOC 2:** Requires patch management procedures
- **HIPAA:** Requires addressing known vulnerabilities
- **ISO 27001:** Requires technical vulnerability management

**Running EOL software may put you out of compliance.**

---

## GPT Guidance

When users ask about LTS and support:

1. **Check the version**: Determine if it's LTS, Current, or EOL
2. **Check the ecosystem**: Different ecosystems have different timelines
3. **Recommend LTS for production**: Unless there's a specific reason not to
4. **Warn about EOL**: Clearly state security risks
5. **Suggest migration paths**: Point to the next LTS version

### Common Questions

**Q: "Is Node.js 18 still supported?"**
A: Check the current date against the EOL schedule. Node.js 18 LTS is supported until April 2025. If asking after that date, recommend upgrading to Node.js 20 or 22 LTS.

**Q: "Should I use Python 3.12 or 3.13?"**
A: Both are currently supported. 3.13 is newer with more features but less tested in production. 3.12 is more mature. For production, either is fine; for stability, 3.12 may have more ecosystem support.

**Q: "My company uses Java 8. Is that okay?"**
A: Java 8 has extended support until 2030+ through some vendors, but you're missing 10+ years of improvements. For new projects, use Java 17 or 21 LTS. For existing projects, plan migration but you're not in immediate danger if using a supported JDK vendor.

**Q: "What's the difference between LTS and Current?"**
A: LTS gets security updates for years (2-5+) and is recommended for production. Current gets the latest features but is only supported until the next version (6-12 months). Use LTS for production, Current for experimentation.

**Q: "Is running EOL software dangerous?"**
A: Yes. EOL software doesn't receive security patches, so known vulnerabilities remain exploitable. The risk increases with internet exposure. Upgrade to a supported version as soon as possible.
