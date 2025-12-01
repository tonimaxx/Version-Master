# Package Manager Versioning

## Overview

Package managers are the primary way developers specify and resolve dependency versions. Each ecosystem has its own version specification syntax, resolution algorithms, and best practices.

---

## npm / yarn / pnpm (JavaScript/Node.js)

### Version Range Syntax

| Syntax | Meaning | Example Match |
|--------|---------|---------------|
| `1.2.3` | Exact version | 1.2.3 only |
| `>1.2.3` | Greater than | 1.2.4, 1.3.0, 2.0.0 |
| `>=1.2.3` | Greater than or equal | 1.2.3, 1.2.4, 2.0.0 |
| `<1.2.3` | Less than | 1.2.2, 1.0.0, 0.9.0 |
| `<=1.2.3` | Less than or equal | 1.2.3, 1.2.2, 1.0.0 |
| `~1.2.3` | Patch-level changes | 1.2.3, 1.2.4, 1.2.99 (not 1.3.0) |
| `^1.2.3` | Minor-level changes | 1.2.3, 1.3.0, 1.99.99 (not 2.0.0) |
| `1.2.x` | Any patch in 1.2 | 1.2.0, 1.2.1, 1.2.99 |
| `1.x` | Any minor in 1 | 1.0.0, 1.2.3, 1.99.99 |
| `*` | Any version | Everything |
| `1.2.3 - 2.3.4` | Range | 1.2.3 to 2.3.4 inclusive |
| `1.2.3 \|\| 2.0.0` | OR | 1.2.3 or 2.0.0 |

### Caret (^) Deep Dive

The caret is the **default** when running `npm install package`:

```
^1.2.3   →  >=1.2.3 <2.0.0    (normal case)
^0.2.3   →  >=0.2.3 <0.3.0    (0.x special case)
^0.0.3   →  >=0.0.3 <0.0.4    (0.0.x special case)
```

**Why the special cases?**
- `0.x.y` indicates unstable software
- `0.0.x` is extremely unstable
- Caret becomes more restrictive to protect against breakage

### Tilde (~) Deep Dive

```
~1.2.3   →  >=1.2.3 <1.3.0    (patch updates only)
~1.2     →  >=1.2.0 <1.3.0    (same as ~1.2.0)
~1       →  >=1.0.0 <2.0.0    (same as ^1.0.0 or 1.x)
```

**When to use tilde:**
- Maximum caution with dependencies
- When minor versions have broken you before
- For dependencies with poor SemVer discipline

### Lock Files

| Tool | Lock File | Purpose |
|------|-----------|---------|
| npm | `package-lock.json` | Exact resolved versions |
| yarn | `yarn.lock` | Exact resolved versions |
| pnpm | `pnpm-lock.yaml` | Exact resolved versions |

**Best practices:**
- Always commit lock files to version control
- Use `npm ci` / `yarn install --frozen-lockfile` in CI
- Don't edit lock files manually

### npm Tags

```bash
npm install package@latest    # Default tag (stable)
npm install package@next      # Next major version (pre-release)
npm install package@beta      # Beta releases
npm install package@canary    # Bleeding edge

# Publishing with tags
npm publish --tag beta
npm publish --tag next
```

### Peer Dependencies

```json
{
  "peerDependencies": {
    "react": "^17.0.0 || ^18.0.0"
  }
}
```

Peer dependencies declare compatibility without installing:
- Host application must provide the dependency
- Version range indicates compatible versions
- npm 7+ auto-installs peers (npm 3-6 did not)

---

## pip / poetry / conda (Python)

### PEP 440 Version Specifiers

| Syntax | Meaning | Example Match |
|--------|---------|---------------|
| `==1.2.3` | Exact | 1.2.3 only |
| `!=1.2.3` | Not equal | Anything except 1.2.3 |
| `>=1.2.3` | Greater or equal | 1.2.3+ |
| `<=1.2.3` | Less or equal | Up to 1.2.3 |
| `>1.2.3` | Greater | 1.2.4+ |
| `<1.2.3` | Less | Before 1.2.3 |
| `~=1.2.3` | Compatible | >=1.2.3, <1.3.0 |
| `~=1.2` | Compatible | >=1.2.0, <2.0.0 |
| `==1.2.*` | Wildcard | 1.2.0, 1.2.1, 1.2.99 |
| `>=1.2,<2.0` | Combined | 1.2.0 to 1.99.99 |

### Compatible Release (~=) Explained

```
~=1.2.3   →  >=1.2.3, <1.3.0   (like npm's ~)
~=1.2     →  >=1.2.0, <2.0.0   (like npm's ^)
~=1.2.0   →  >=1.2.0, <1.3.0   (patch updates only)
```

### PEP 440 Pre-release Syntax

```
1.0a1      # Alpha 1
1.0b2      # Beta 2
1.0rc1     # Release candidate 1
1.0.dev1   # Development release
1.0.post1  # Post-release (hotfix)
```

**Installing pre-releases:**
```bash
pip install package              # Stable only
pip install --pre package        # Include pre-releases
pip install 'package>=1.0a1'     # Specific pre-release range
```

### requirements.txt vs pyproject.toml

**requirements.txt** (pip native):
```
requests>=2.28.0,<3.0.0
flask~=2.3.0
numpy==1.24.3
```

**pyproject.toml** (modern Python):
```toml
[project]
dependencies = [
    "requests>=2.28.0,<3.0.0",
    "flask~=2.3.0",
    "numpy==1.24.3",
]
```

### Lock Files

| Tool | Lock File | Command |
|------|-----------|---------|
| pip-tools | `requirements.txt` (compiled) | `pip-compile` |
| poetry | `poetry.lock` | `poetry lock` |
| pdm | `pdm.lock` | `pdm lock` |
| pipenv | `Pipfile.lock` | `pipenv lock` |

**pip-tools example:**
```bash
# requirements.in (what you write)
flask>=2.0

# requirements.txt (compiled, exact versions)
flask==2.3.3
werkzeug==2.3.7
...
```

---

## Cargo (Rust)

### Version Requirements

| Syntax | Meaning |
|--------|---------|
| `1.2.3` | >=1.2.3 <2.0.0 (Cargo default, like ^) |
| `^1.2.3` | Same as above (explicit caret) |
| `~1.2.3` | >=1.2.3 <1.3.0 (patch only) |
| `*` | Any version |
| `1.*` | >=1.0.0 <2.0.0 |
| `1.2.*` | >=1.2.0 <1.3.0 |
| `>=1.2.3` | At least 1.2.3 |
| `>=1.2.3, <2.0.0` | Range |

### Cargo.toml

```toml
[dependencies]
serde = "1.0"              # ^1.0.0 (SemVer compatible)
serde_json = "1.0.108"     # ^1.0.108
tokio = { version = "1.35", features = ["full"] }

[dev-dependencies]
criterion = "0.5"
```

### Cargo.lock

- **Libraries:** Don't commit Cargo.lock (let consumers resolve)
- **Binaries/apps:** Do commit Cargo.lock (reproducible builds)

```bash
cargo update              # Update all to latest compatible
cargo update -p serde     # Update specific package
```

### Rust Edition (Not a Version)

```toml
[package]
edition = "2021"   # Rust language edition (2015, 2018, 2021)
```

Editions are separate from version numbers; they control language features.

---

## Maven / Gradle (Java)

### Maven Version Ranges

| Syntax | Meaning |
|--------|---------|
| `1.0` | Soft requirement (prefer 1.0) |
| `[1.0]` | Hard requirement (exactly 1.0) |
| `[1.0,2.0)` | 1.0 <= x < 2.0 |
| `[1.0,2.0]` | 1.0 <= x <= 2.0 |
| `[1.0,)` | x >= 1.0 |
| `(,2.0]` | x <= 2.0 |
| `(1.0,2.0)` | 1.0 < x < 2.0 |

**Square bracket = inclusive, parenthesis = exclusive**

### SNAPSHOT Versions

```xml
<version>1.0.0-SNAPSHOT</version>
```

**SNAPSHOT characteristics:**
- Mutable: Same version can have different contents
- Maven checks for updates on each build
- Never deploy SNAPSHOTs to production
- Used during active development

**Release versions:**
```xml
<version>1.0.0</version>           <!-- Final release -->
<version>1.0.0-RC1</version>       <!-- Release candidate -->
<version>1.0.0-alpha-1</version>   <!-- Alpha -->
```

### Bill of Materials (BOM)

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.2.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

BOMs provide curated, compatible dependency versions.

### Gradle Version Syntax

```groovy
dependencies {
    implementation 'com.google.guava:guava:32.1.3-jre'  // Exact
    implementation 'com.google.guava:guava:32.+'        // Latest 32.x
    implementation 'com.google.guava:guava:latest.release'  // Latest
}
```

---

## NuGet (.NET)

### Version Range Syntax

| Syntax | Meaning |
|--------|---------|
| `1.0` | Minimum version (>=1.0) |
| `(,1.0]` | Maximum version (<=1.0) |
| `[1.0]` | Exact version |
| `[1.0,2.0]` | Range inclusive |
| `(1.0,2.0)` | Range exclusive |
| `[1.0,2.0)` | Min inclusive, max exclusive |

### PackageReference (SDK-style)

```xml
<ItemGroup>
    <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
    <PackageReference Include="Serilog" Version="[3.0.0,4.0.0)" />
</ItemGroup>
```

### Floating Versions

```xml
<PackageReference Include="NuGet.Versioning" Version="*" />      <!-- Latest -->
<PackageReference Include="NuGet.Versioning" Version="6.*" />    <!-- Latest 6.x -->
<PackageReference Include="NuGet.Versioning" Version="6.4.*" />  <!-- Latest 6.4.x -->
```

### Lock Files

```bash
dotnet restore --locked-mode    # Fail if lock file outdated
```

Lock file: `packages.lock.json`

---

## Go Modules

### go.mod Version Syntax

```go
module example.com/myapp

go 1.21

require (
    github.com/gin-gonic/gin v1.9.1
    golang.org/x/crypto v0.17.0
)
```

### Version Selection

Go uses **Minimal Version Selection (MVS):**
- Selects the minimum version that satisfies all requirements
- Deterministic without a lock file
- Different from "latest compatible" used by most managers

### Major Version Paths

```go
// v0 and v1: Normal import path
import "github.com/go-redis/redis/v9"

// v2+: Version in import path
import "github.com/go-redis/redis/v9"  // v9.x.x
```

**Why?** Import compatibility rule: "If an old package and new package have the same import path, the new package must be backwards compatible."

### go.sum

```
github.com/gin-gonic/gin v1.9.1 h1:4idEAn...
github.com/gin-gonic/gin v1.9.1/go.mod h1:RdK...
```

- Contains cryptographic hashes of modules
- Should be committed to version control
- Ensures integrity and reproducibility

### Updating Dependencies

```bash
go get -u             # Update all dependencies
go get -u ./...       # Update all (including test deps)
go get package@v1.2.3 # Specific version
go get package@latest # Latest version
go mod tidy           # Remove unused, add missing
```

---

## RubyGems (Ruby)

### Gemfile Syntax

```ruby
source 'https://rubygems.org'

gem 'rails', '~> 7.1.0'      # Pessimistic constraint
gem 'puma', '>= 5.0'         # At least 5.0
gem 'bootsnap', '1.17.0'     # Exact version
gem 'rack', '>= 2.0', '< 4'  # Range
```

### Pessimistic Version Constraint (~>)

```ruby
~> 2.0.3   # >= 2.0.3 and < 2.1.0
~> 2.0     # >= 2.0.0 and < 3.0.0
~> 2       # >= 2.0.0 and < 3.0.0
```

The **pessimistic constraint** allows the last digit to increment.

### Gemfile.lock

```
GEM
  remote: https://rubygems.org/
  specs:
    actioncable (7.1.2)
      actionpack (= 7.1.2)
      ...
```

Always commit `Gemfile.lock` for applications.

---

## Dependency Resolution Strategies

### npm/yarn/pnpm

```
Strategy: "Latest compatible"
- Install the latest version matching the range
- Nested dependencies can have different versions
- node_modules can be large
```

### pip

```
Strategy: "First found compatible"
- Can result in conflicts
- No built-in resolution (use pip-tools or poetry)
- Flat installation (one version per package)
```

### Cargo

```
Strategy: "Maximum compatible with unification"
- Unifies compatible versions
- Excellent conflict detection
- Lock file ensures reproducibility
```

### Go

```
Strategy: "Minimal Version Selection (MVS)"
- Uses minimum satisfying version
- Reproducible without lock file
- Predictable and deterministic
```

---

## Lockfile Best Practices

### When to Commit

| Type | Commit Lock? | Reason |
|------|--------------|--------|
| Application | Yes | Reproducible deployments |
| Library | No (usually) | Let consumers resolve |
| Monorepo | Yes | Consistent builds |

### Lock File Hygiene

```bash
# Regenerate to fix corruption
rm package-lock.json && npm install

# Update specific package
npm update lodash

# Update all within ranges
npm update

# Install exactly from lock
npm ci
```

---

## Automated Dependency Updates

### Dependabot (GitHub)

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
```

### Renovate

```json
// renovate.json
{
  "extends": ["config:base"],
  "packageRules": [
    {
      "matchPackagePatterns": ["*"],
      "groupName": "all dependencies"
    }
  ]
}
```

### Best Practices

- Group related updates (all React packages together)
- Auto-merge patch updates (low risk)
- Require manual review for major updates
- Keep CI/CD running on PRs

---

## Security Scanning

### npm

```bash
npm audit              # Check for vulnerabilities
npm audit fix          # Auto-fix compatible updates
npm audit fix --force  # Force fix (may break things)
```

### pip

```bash
pip-audit              # Check vulnerabilities
safety check           # Alternative scanner
```

### Cargo

```bash
cargo audit            # Security audit
cargo deny             # Policy enforcement
```

### General Tools

- **Snyk:** Multi-language vulnerability scanning
- **OWASP Dependency-Check:** Enterprise scanning
- **GitHub Security Advisories:** Built into GitHub

---

## GPT Guidance

When users ask about package manager versions:

1. **Identify the ecosystem**: npm, pip, cargo, etc.
2. **Explain the syntax**: What the range means
3. **Recommend best practices**: Lock files, update strategies
4. **Warn about risks**: Overly loose ranges, no lock files

### Common Questions

**Q: "What does ^1.2.3 mean in npm?"**
A: It means "compatible with 1.2.3" which translates to >=1.2.3 <2.0.0. It allows minor and patch updates but not major version changes.

**Q: "Should I use ^ or ~ in package.json?"**
A: Use `^` (caret) for most dependencies - it's the default and allows minor updates. Use `~` (tilde) when you want only patch updates, typically for dependencies with poor SemVer discipline.

**Q: "Should I commit my lock file?"**
A: Yes, if it's an application. Lock files ensure everyone gets exactly the same dependencies. For libraries, it's usually not committed so consumers can resolve their own compatible versions.

**Q: "What's a SNAPSHOT version in Maven?"**
A: SNAPSHOT versions are mutable development versions. The same SNAPSHOT version can have different contents over time. They should never be used in production; they're for active development.

**Q: "Why does my pip install give different results on different machines?"**
A: pip doesn't use a lock file by default. Use pip-tools (`pip-compile`) or poetry to generate a lock file for reproducible installations.
