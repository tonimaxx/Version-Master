# Calendar Versioning (CalVer) - Complete Guide

## Overview

Calendar Versioning (CalVer) is a versioning scheme that incorporates date or time elements into version numbers. Unlike Semantic Versioning which communicates compatibility, CalVer communicates **when** a release was made.

**When CalVer excels:**
- Time-based release cycles
- Products where "freshness" matters
- Projects without traditional API stability guarantees
- Applications rather than libraries

---

## CalVer Formats

CalVer is flexible and comes in many formats. The official CalVer specification (calver.org) defines these components:

### Date Components

| Component | Description | Example |
|-----------|-------------|---------|
| `YYYY` | Full year | 2025 |
| `YY` | Short year | 25 |
| `0Y` | Zero-padded short year | 05, 25 |
| `MM` | Month | 1, 2, ... 11, 12 |
| `0M` | Zero-padded month | 01, 02, ... 11, 12 |
| `WW` | Week of year | 1, 2, ... 52, 53 |
| `0W` | Zero-padded week | 01, 02, ... 52, 53 |
| `DD` | Day of month | 1, 2, ... 30, 31 |
| `0D` | Zero-padded day | 01, 02, ... 30, 31 |

### Additional Components

| Component | Description | Example |
|-----------|-------------|---------|
| `MAJOR` | Breaking changes (SemVer-style) | 0, 1, 2... |
| `MINOR` | Feature additions | 0, 1, 2... |
| `MICRO` / `PATCH` | Bug fixes | 0, 1, 2... |
| `MODIFIER` | Pre-release tag | alpha, beta, rc |

---

## Common CalVer Schemes

### YYYY.MM (Year.Month)

```
2024.04
2024.10
2025.01
```

**Used by:** JetBrains IDEs (partial), some enterprise software

**Characteristics:**
- One release per month maximum
- Clear indication of release timing
- No indication of release significance

### YY.MM (Short Year.Month)

```
24.04
24.10
25.01
```

**Used by:** Ubuntu

**Characteristics:**
- More compact than YYYY.MM
- Familiar format (especially for Ubuntu users)
- Works well until 2100

### YYYY.MM.DD (Year.Month.Day)

```
2024.12.15
2025.01.05
```

**Used by:** Some nightly/daily release projects

**Characteristics:**
- Allows multiple releases per month
- Precise release dating
- Good for rapidly evolving projects

### YYYY.MINOR.MICRO (Year + SemVer-like)

```
2024.1.0
2024.2.0
2024.2.1
```

**Used by:** pip, Black (Python formatter)

**Characteristics:**
- Combines time context with change magnitude
- MINOR resets when YYYY changes
- Good hybrid approach

### YYYY.0M.MICRO

```
2024.04.0
2024.04.1
2024.10.0
```

**Used by:** Various projects

**Characteristics:**
- Zero-padded months sort correctly as strings
- MICRO allows multiple releases per month

---

## Real-World CalVer Examples

### Ubuntu

**Format:** `YY.MM`

```
Ubuntu 22.04 LTS  (April 2022, Long Term Support)
Ubuntu 22.10      (October 2022, interim release)
Ubuntu 23.04      (April 2023, interim release)
Ubuntu 24.04 LTS  (April 2024, Long Term Support)
Ubuntu 24.10      (October 2024, interim release)
```

**Pattern:**
- LTS releases: April of even years (22.04, 24.04, 26.04)
- Interim releases: Every April and October
- Support period: LTS = 5 years, Interim = 9 months

### JetBrains IDEs (IntelliJ, PyCharm, etc.)

**Format:** `YYYY.N` where N is release number within year

```
2024.1        First major release of 2024
2024.1.1      Patch for 2024.1
2024.2        Second major release of 2024
2024.2.3      Third patch for 2024.2
2024.3        Third major release of 2024
```

**Pattern:**
- Usually 3 major releases per year (.1, .2, .3)
- Patch releases add a third number
- Early Access Program (EAP) adds suffix: `2024.3-EAP`

### pip (Python Package Installer)

**Format:** `YYYY.MINOR` or `YYYY.MINOR.MICRO`

```
24.0      January 2024
24.1      May 2024
24.2      August 2024
24.3      November 2024
24.3.1    Patch release
```

**Pattern:**
- Year-based major version
- Sequential minor versions within year
- Micro for patches

### Black (Python Code Formatter)

**Format:** `YY.MINOR.MICRO`

```
24.1.0
24.1.1
24.2.0
24.3.0
24.4.0
24.4.1
24.4.2
```

### Terraform

**Format:** `MAJOR.MINOR.PATCH` (SemVer) but with CalVer-influenced release timing

Terraform uses SemVer but releases on a predictable calendar schedule, blending both approaches.

### Windows 10/11 Feature Updates

**Format:** `YYMM` (displayed as "Version YYMM")

```
Version 22H2   (2022, second half)
Version 23H2   (2023, second half)
Version 24H2   (2024, second half)
```

**Pattern:**
- H1 = first half of year, H2 = second half
- Major feature updates roughly twice per year
- Build numbers separate from marketing versions

---

## CalVer vs SemVer: When to Use Which

### Use CalVer When:

| Scenario | Reason |
|----------|--------|
| **Time-based releases** | You ship on a schedule (monthly, quarterly) |
| **Applications** | End-user apps where API stability isn't primary concern |
| **Services** | SaaS products, web applications |
| **Distributions** | OS releases, bundled software packages |
| **No stable API** | Your interface changes frequently |
| **Marketing alignment** | Version needs to convey "freshness" |
| **Deprecation-driven** | Old versions automatically become outdated |

### Use SemVer When:

| Scenario | Reason |
|----------|--------|
| **Libraries/packages** | Consumers need to know about breaking changes |
| **APIs** | Version communicates compatibility contract |
| **Long-term support** | Multiple versions maintained simultaneously |
| **Dependency management** | Package managers rely on SemVer semantics |
| **Breaking changes matter** | Users need warning about incompatibilities |

### Decision Flowchart

```
Is your software consumed as a dependency by other software?
├── YES → SemVer (compatibility matters)
└── NO → Continue...

Do you release on a predictable time schedule?
├── YES → CalVer works well
└── NO → Continue...

Is "when was this released" more important than "what changed"?
├── YES → CalVer
└── NO → SemVer

Are you shipping to end users (not developers)?
├── YES → CalVer or marketing versions
└── NO → Probably SemVer
```

---

## Hybrid Approaches

Many projects combine CalVer and SemVer elements:

### Year-Major with SemVer-style Minor/Patch

```
2024.1.0    First feature release of 2024
2024.1.1    Bug fix
2024.2.0    Second feature release
2024.2.1    Bug fix
2025.0.0    First release of 2025 (or 2025.1.0)
```

**Advantage:** Time context + change magnitude

### SemVer with CalVer Build Metadata

```
1.5.0+20250115          SemVer with build date
2.0.0-rc.1+2025.01.20   RC with date
```

**Advantage:** Full SemVer compatibility + timestamp information

### Calendar-Gated Major Versions

Some projects bump MAJOR on a time basis regardless of breaking changes:

```
If it's a new year → bump MAJOR
Otherwise → use MINOR/PATCH normally
```

**Example:** `2024.1.0` → `2024.2.0` → `2025.0.0`

---

## CalVer Precedence and Sorting

Unlike SemVer, CalVer doesn't have a universal sorting specification. However, most formats sort correctly with these considerations:

### Formats That Sort Correctly (Lexicographically)

```
YYYY.0M.DD    →  2024.01.05 < 2024.01.15 < 2024.12.01
YYYY.0M       →  2024.01 < 2024.02 < 2024.12
```

### Formats That DON'T Sort Correctly

```
YYYY.M        →  2024.10 < 2024.2  (WRONG! String sort)
YY.M.PATCH    →  24.10.0 < 24.2.0   (WRONG!)
```

**Solution:** Use zero-padded months (0M) for correct sorting:
```
24.02.0 < 24.10.0  (Correct!)
```

---

## Migrating Between Versioning Schemes

### From SemVer to CalVer

```
Current: 2.5.3 (SemVer)

Options:
1. Hard cut: Next release is 2024.1.0
2. Bridging: 2.5.3 → 2024.0.0 (year becomes major)
3. Documentation: Clearly announce the switch
```

**Considerations:**
- Package managers may struggle with apparent "downgrade"
- Communicate clearly to users
- Consider epoch (see Advanced section)

### From CalVer to SemVer

```
Current: 2024.3.2 (CalVer)

Options:
1. Reset: Next release is 1.0.0
2. Preserve: 2024.3.2 → 2025.0.0 (treat year as major)
```

**Considerations:**
- Only meaningful if you're adding API stability guarantees
- Users may be confused by apparent version "reset"

---

## CalVer Edge Cases

### Year Rollover

What happens when the year changes?

```
2024.12.0    Last release of 2024
2025.01.0    First release of 2025
   OR
2025.1.0     (resetting MINOR)
```

**Decision:** Document whether MINOR resets at year boundary.

### Multiple Releases Per Day

If using `YYYY.MM.DD`, what happens with multiple releases?

```
2024.12.15.0    First release
2024.12.15.1    Second release (add counter)
   OR
2024.12.15+1    Using build metadata
```

### Patch Releases for Old CalVer Versions

How to patch an old date-based version?

```
2023.06.0     Original release (June 2023)
2023.06.1     Security patch (released in December 2024)
```

The patch date doesn't match the version date - this is acceptable and expected.

---

## CalVer Tools and Automation

### Python: setuptools-calver

```python
# pyproject.toml
[tool.setuptools-calver]
format = "{YYYY}.{MM}.{PATCH}"
```

### Generic: bump2version with CalVer

```ini
# .bumpversion.cfg
[bumpversion]
current_version = 2024.1.0

[bumpversion:part:year]
values = 2024, 2025, 2026, ...

[bumpversion:part:month]
values = 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12
```

### Git Tags

```bash
# Tag with CalVer
git tag -a 2024.12.0 -m "December 2024 release"
git push origin 2024.12.0
```

---

## GPT Guidance

When users ask about CalVer:

1. **Identify the format**: Determine which CalVer variant they're using
2. **Extract the date**: Help them understand when the release was made
3. **Compare with current date**: Assess if the version is "fresh" or old
4. **Consider the ecosystem**: Some ecosystems expect CalVer (Ubuntu), others SemVer
5. **Advise on choice**: Help them choose between CalVer and SemVer based on their needs

### Common Questions

**Q: "What does Ubuntu 24.04 mean?"**
A: Ubuntu 24.04 was released in April 2024. The "24" is the year (2024), and "04" is the month (April). LTS releases come in April of even years.

**Q: "Is 2024.1 older or newer than 2024.10?"**
A: 2024.10 is newer (October) compared to 2024.1 (January). Note: String sorting would incorrectly put 2024.10 before 2024.2, which is why zero-padded formats (2024.01, 2024.10) are preferred.

**Q: "Should I use CalVer for my library?"**
A: Generally, libraries benefit from SemVer because consumers need to understand compatibility. CalVer is better for applications, services, or distributions where time-based releases make more sense.

**Q: "What's the latest JetBrains version format?"**
A: JetBrains uses `YYYY.N.PATCH` format. For example, 2024.3.1 means the third major release of 2024, first patch. The latest would typically be 2024.3.x (as of late 2024).
