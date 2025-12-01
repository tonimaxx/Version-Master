# Container & Cloud Versioning

## Overview

Container images, Kubernetes, Infrastructure as Code, and cloud services each have their own versioning patterns. Understanding these is critical for building reliable, reproducible cloud infrastructure.

---

## Docker Image Versioning

### Image Reference Format

```
[registry/][namespace/]repository[:tag][@digest]

Examples:
nginx                                      # Default: docker.io/library/nginx:latest
nginx:1.25.3                              # With version tag
nginx:1.25.3-alpine                       # With variant tag
myregistry.io/myteam/myapp:v2.5.1         # Full reference
nginx@sha256:abc123...                    # By digest (immutable)
```

### Tag Strategies

**SemVer Tags:**
```
myapp:1.0.0
myapp:1.0.1
myapp:1.1.0
myapp:2.0.0
```

**Floating Tags (Aliases):**
```
myapp:latest          # Most recent build
myapp:1               # Latest 1.x.x
myapp:1.2             # Latest 1.2.x
myapp:stable          # Production-ready
```

**Date-Based Tags:**
```
myapp:20240115
myapp:2024.01.15
myapp:2024-01-15-abc123
```

**Git-Based Tags:**
```
myapp:main            # Branch name
myapp:abc123f         # Short commit SHA
myapp:abc123f456789   # Full commit SHA
myapp:v1.0.0          # Git tag
```

### The "latest" Tag Problem

```
⚠️  WARNING: "latest" is NOT what you think!

"latest" does NOT mean:
❌ Most recently pushed image
❌ Newest version
❌ Automatically updated

"latest" IS:
✓ Just a tag name (like any other)
✓ Updated only when explicitly pushed
✓ Defaults when no tag specified
```

**Best practice:**
```yaml
# Bad - unpredictable
image: nginx:latest

# Good - specific version
image: nginx:1.25.3

# Better - with digest
image: nginx:1.25.3@sha256:abc123...
```

### Digest Pinning

Digests are immutable content addresses:

```
# Same tag can have different content over time
nginx:1.25.3          # Content can change (rebuild)

# Digest is immutable
nginx@sha256:6af79ae5de407283dce8b0d8bf7f3d68e23e9b0ce96f2f6ab22e1df70a5ca3eb
```

**When to use digests:**
- Security-critical deployments
- Compliance requirements
- Reproducing exact environments
- Production systems

### Multi-Architecture Tags

```
myapp:1.0.0           # Manifest list (multi-arch)
├── linux/amd64       # Intel/AMD 64-bit
├── linux/arm64       # ARM 64-bit (Apple Silicon, AWS Graviton)
├── linux/arm/v7      # ARM 32-bit (Raspberry Pi)
└── windows/amd64     # Windows containers
```

### Variant Tags

```
nginx:1.25.3                    # Default (Debian-based)
nginx:1.25.3-alpine             # Alpine Linux (smaller)
nginx:1.25.3-perl               # With Perl support
nginx:1.25.3-alpine-perl        # Combined variants

python:3.12                     # Full image
python:3.12-slim                # Minimal Debian
python:3.12-alpine              # Alpine-based
python:3.12-bookworm            # Specific Debian version
```

---

## Kubernetes Versioning

### Kubernetes Version Format

```
v1.31.2
├── 1   → Major version (very rare changes)
├── 31  → Minor version (every ~4 months)
└── 2   → Patch version (bug/security fixes)
```

### Version Skew Policy

Kubernetes components must maintain version compatibility:

```
┌─────────────────────────────────────────────────────────────┐
│ Component            │ Skew from kube-apiserver            │
├──────────────────────┼─────────────────────────────────────┤
│ kube-controller-     │ Same minor or 1 minor older         │
│ manager, scheduler   │                                     │
├──────────────────────┼─────────────────────────────────────┤
│ kubelet              │ Same, 1 older, or 2 older minor     │
├──────────────────────┼─────────────────────────────────────┤
│ kube-proxy           │ Same minor as kubelet               │
├──────────────────────┼─────────────────────────────────────┤
│ kubectl              │ ±1 minor version                    │
└──────────────────────┴─────────────────────────────────────┘

Example: If API server is 1.31.x
- Controller manager: 1.31.x or 1.30.x
- Kubelet: 1.31.x, 1.30.x, or 1.29.x
- kubectl: 1.30.x, 1.31.x, or 1.32.x
```

### Kubernetes API Versions

```yaml
apiVersion: v1                    # Core/stable
apiVersion: apps/v1               # Apps group, stable
apiVersion: batch/v1              # Batch group, stable
apiVersion: networking.k8s.io/v1  # Networking group, stable

# Beta versions (may change)
apiVersion: admissionregistration.k8s.io/v1beta1

# Alpha versions (experimental)
apiVersion: storage.k8s.io/v1alpha1
```

**API Version Lifecycle:**
```
v1alpha1 → v1alpha2 → v1beta1 → v1beta2 → v1
   │          │          │          │       │
   └──────────┴──────────┴──────────┴───────┘
              May have breaking changes
```

### Kubernetes Deprecation Policy

```
API Version Deprecated:
- Announcement: Release notes, deprecation warnings
- Minimum support: 2 releases after deprecation
- Removal: Only in major version (or after policy period)

Example:
- v1.25: extensions/v1beta1 Ingress removed
- v1.22: batch/v1beta1 CronJob deprecated
- v1.25: batch/v1beta1 CronJob removed
```

---

## Helm Chart Versioning

### Chart.yaml

```yaml
apiVersion: v2              # Helm 3 chart API
name: my-application
version: 1.2.3             # Chart version (SemVer)
appVersion: "2.5.1"        # Application version (informational)
```

**Two versions:**
- `version`: Chart package version (MUST be SemVer)
- `appVersion`: Version of the app being deployed (can be anything)

### Versioning Best Practices

```yaml
# Chart version tracks chart changes
version: 1.0.0    # Initial chart
version: 1.0.1    # Fix template bug
version: 1.1.0    # Add new configuration option
version: 2.0.0    # Breaking change in values.yaml

# App version tracks application
appVersion: "2.5.1"   # Your app's version
appVersion: "3.0.0"   # App updated, but chart might stay same
```

### Dependencies

```yaml
dependencies:
  - name: postgresql
    version: "~12.1.0"      # Patch updates only
    repository: https://charts.bitnami.com/bitnami
  - name: redis
    version: "^17.0.0"      # Minor updates OK
    repository: https://charts.bitnami.com/bitnami
```

---

## Terraform Versioning

### Terraform Core Version

```hcl
terraform {
  required_version = ">= 1.6.0, < 2.0.0"
}
```

### Provider Versions

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"         # 5.x, any minor
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = ">= 2.20, < 3.0"  # Range
    }
  }
}
```

### Version Constraints

| Syntax | Meaning |
|--------|---------|
| `= 1.0.0` | Exactly 1.0.0 |
| `!= 1.0.0` | Not 1.0.0 |
| `> 1.0.0` | Greater than |
| `>= 1.0.0` | Greater than or equal |
| `< 1.0.0` | Less than |
| `<= 1.0.0` | Less than or equal |
| `~> 1.0.0` | Pessimistic (~1.0.x) |
| `~> 1.0` | Pessimistic (~1.x) |

### Lock File (.terraform.lock.hcl)

```hcl
# This file is maintained automatically by "terraform init".
provider "registry.terraform.io/hashicorp/aws" {
  version     = "5.31.0"
  constraints = "~> 5.0"
  hashes = [
    "h1:abc123...",
    "zh:def456...",
  ]
}
```

**Best practices:**
- Commit `.terraform.lock.hcl` to version control
- Run `terraform init -upgrade` to update
- Review lock file changes in code review

### State Version

```json
{
  "version": 4,
  "terraform_version": "1.6.5",
  "serial": 42,
  ...
}
```

The state file has its own version for compatibility.

---

## Cloud Provider API Versioning

### AWS

```
Service API versions embedded in service names/endpoints:

# EC2 (date-based versions in API actions)
Action=RunInstances&Version=2016-11-15

# S3 (version in headers for object versioning)
x-amz-version-id: abc123

# API Gateway
/v1/apis
/v2/apis

# SDK versions
aws-sdk-go-v2
boto3 (Python)
```

### Azure

```
Date-based API versions:

# Resource Manager
api-version=2024-01-01

# Example request
GET https://management.azure.com/subscriptions/{id}/resourceGroups?api-version=2024-01-01

# Bicep/ARM templates
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  ...
}
```

### Google Cloud

```
Version in API path:

# Compute Engine
compute.googleapis.com/v1/...
compute.googleapis.com/beta/...
compute.googleapis.com/alpha/...

# Cloud Functions
cloudfunctions.googleapis.com/v1/...
cloudfunctions.googleapis.com/v2/...
```

---

## Serverless Versioning

### AWS Lambda

```
Function versioning:
├── $LATEST            # Mutable, latest code
├── 1                  # Immutable version
├── 2                  # Immutable version
└── 3                  # Immutable version

Aliases (pointers to versions):
├── dev    → $LATEST
├── staging → 2
└── prod   → 1
```

**Lambda ARN formats:**
```
# Function (latest)
arn:aws:lambda:us-east-1:123456789012:function:my-function

# Version
arn:aws:lambda:us-east-1:123456789012:function:my-function:1

# Alias
arn:aws:lambda:us-east-1:123456789012:function:my-function:prod
```

### Azure Functions

```
# Host version (runtime)
FUNCTIONS_EXTENSION_VERSION=~4

# Function app version
Application Settings or deployment slots
```

### Google Cloud Functions

```
# Generation
1st gen vs 2nd gen (Cloud Run based)

# Runtime versions
nodejs20, python312, go122
```

---

## Database Schema Versioning

### Migration Tools

**Flyway:**
```
V1__Create_users_table.sql
V2__Add_email_column.sql
V3__Create_orders_table.sql
V2.1__Add_index.sql          # Sub-version
R__Refresh_views.sql          # Repeatable
```

**Liquibase:**
```xml
<changeSet id="1" author="dev">
    <createTable tableName="users">...</createTable>
</changeSet>
<changeSet id="2" author="dev">
    <addColumn tableName="users">...</addColumn>
</changeSet>
```

**Rails/ActiveRecord:**
```
20240115120000_create_users.rb
20240115130000_add_email_to_users.rb
```

### Version Table

Most migration tools track versions in a table:

```sql
-- Flyway
SELECT * FROM flyway_schema_history;

-- Liquibase
SELECT * FROM DATABASECHANGELOG;

-- Django
SELECT * FROM django_migrations;
```

---

## Infrastructure as Code Versioning

### Pulumi

```typescript
// Pulumi.yaml
name: my-infrastructure
runtime: nodejs
description: My infrastructure

// Package version
{
  "dependencies": {
    "@pulumi/aws": "^6.0.0",
    "@pulumi/pulumi": "^3.0.0"
  }
}
```

### CloudFormation

```yaml
AWSTemplateFormatVersion: "2010-09-09"  # Always this value
Description: My stack

# No versioning of templates (use Git)
# Stack updates create new versions implicitly
```

### CDK

```json
{
  "dependencies": {
    "aws-cdk-lib": "^2.120.0",
    "constructs": "^10.0.0"
  }
}
```

---

## CI/CD Image Tagging Strategies

### Git-Centric Tagging

```yaml
# GitHub Actions example
- name: Build and tag
  run: |
    # Branch builds
    docker build -t myapp:${{ github.ref_name }} .

    # PR builds
    docker build -t myapp:pr-${{ github.event.number }} .

    # Tagged releases
    if [[ "${{ github.ref }}" == refs/tags/* ]]; then
      docker build -t myapp:${{ github.ref_name }} .
      docker build -t myapp:latest .
    fi
```

### Comprehensive Tagging

```yaml
tags: |
  myapp:latest
  myapp:1.0.0
  myapp:1.0
  myapp:1
  myapp:sha-abc123f
  myapp:main
  myapp:20240115
```

### Immutable vs Mutable Tags

```
Immutable (recommended for production):
├── myapp:1.0.0
├── myapp:sha-abc123f
└── myapp@sha256:...

Mutable (use with caution):
├── myapp:latest
├── myapp:main
└── myapp:stable
```

---

## Best Practices Summary

### Docker Images

```
✓ Use specific version tags (nginx:1.25.3)
✓ Consider digest pinning for production
✓ Create multi-arch images
✓ Tag with git SHA for traceability
✗ Don't rely on :latest in production
✗ Don't use mutable tags for critical systems
```

### Kubernetes

```
✓ Stay within version skew policy
✓ Use stable API versions when available
✓ Plan upgrades for deprecated APIs
✓ Test with kubectl version matching cluster
```

### Infrastructure as Code

```
✓ Pin provider versions
✓ Commit lock files
✓ Use version constraints (not exact)
✓ Test upgrades in non-production first
```

---

## GPT Guidance

When users ask about container/cloud versioning:

1. **Identify the component**: Docker, K8s, Terraform, etc.
2. **Explain tag semantics**: What the version/tag means
3. **Warn about pitfalls**: :latest problems, mutable tags
4. **Recommend best practices**: Digest pinning, version constraints
5. **Consider the context**: Development vs production requirements

### Common Questions

**Q: "Should I use :latest in my Kubernetes deployment?"**
A: No. `:latest` is mutable and can change unexpectedly. Use specific version tags (`:1.25.3`) or digest pinning for production. `:latest` is OK for local development only.

**Q: "What Kubernetes version should I use?"**
A: Use a version within the support window (typically N-2 from latest). Check your cloud provider's supported versions. As of late 2024, 1.28-1.31 are current. Avoid EOL versions.

**Q: "How do I version my Docker images?"**
A: Use SemVer tags for releases (`myapp:1.2.3`), git SHA for builds (`myapp:sha-abc123`), and branch names for CI (`myapp:main`). Create aliases like `:1.2` and `:1` for convenience.

**Q: "Should I commit terraform.lock.hcl?"**
A: Yes, always. It ensures reproducible builds and catches provider updates in code review. Run `terraform init -upgrade` when you intentionally want to update.

**Q: "What's the difference between Helm chart version and appVersion?"**
A: `version` is the chart's own version (package version) and must be SemVer. `appVersion` is informational - it's the version of the application being deployed. They're independent and can change separately.
