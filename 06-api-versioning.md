# API Versioning Strategies

## Overview

API versioning is how you manage changes to your API over time while maintaining compatibility with existing clients. Unlike library versioning, APIs are consumed by external parties who can't easily update, making versioning decisions critical.

---

## Why API Versioning Matters

```
Without versioning:
┌─────────────────────────────────────────────────────────┐
│  API Change → All clients break immediately             │
│  No rollback possible                                   │
│  Clients forced to update or fail                       │
└─────────────────────────────────────────────────────────┘

With versioning:
┌─────────────────────────────────────────────────────────┐
│  API v1 continues working                               │
│  New clients use v2                                     │
│  Old clients migrate on their schedule                  │
│  Deprecation provides transition time                   │
└─────────────────────────────────────────────────────────┘
```

---

## Versioning Strategies

### 1. URL Path Versioning

The version is part of the URL path.

```
GET /api/v1/users
GET /api/v2/users
GET /api/v3/users
```

**Advantages:**
- Highly visible and explicit
- Easy to understand
- Simple routing configuration
- Easy to test in browser
- Clear documentation

**Disadvantages:**
- Not REST-purist (resource should have one URI)
- Creates "parallel universes" of endpoints
- Can lead to code duplication

**Examples:**
- GitHub: `api.github.com/v3/users`
- Twitter: `api.twitter.com/2/users`
- Stripe: `api.stripe.com/v1/customers`

**Implementation:**

```javascript
// Express.js
app.use('/api/v1', v1Router);
app.use('/api/v2', v2Router);
```

```python
# FastAPI
app.include_router(v1_router, prefix="/api/v1")
app.include_router(v2_router, prefix="/api/v2")
```

---

### 2. Query Parameter Versioning

The version is specified as a query parameter.

```
GET /api/users?version=1
GET /api/users?version=2
GET /api/users?api-version=2024-01-15
```

**Advantages:**
- Single URL per resource (more RESTful)
- Optional parameter (default version)
- Easy to add to existing APIs

**Disadvantages:**
- Less visible than URL versioning
- Can be overlooked in documentation
- Query string pollution

**Examples:**
- Google APIs (some): `?v=3`
- Azure (some): `?api-version=2024-01-01`

---

### 3. Header Versioning

The version is specified in HTTP headers.

**Custom Header:**
```http
GET /api/users HTTP/1.1
X-API-Version: 2
```

**Accept Header:**
```http
GET /api/users HTTP/1.1
Accept: application/vnd.myapi.v2+json
```

**Advantages:**
- Clean URLs
- Proper content negotiation
- Most RESTful approach
- Separation of concerns

**Disadvantages:**
- Harder to test (can't just use browser)
- Less discoverable
- More complex documentation
- CDN/proxy complications

**Examples:**
- GitHub (also supports): `Accept: application/vnd.github.v3+json`
- Stripe (also supports): `Stripe-Version: 2024-01-01`

---

### 4. Content Negotiation (Media Type Versioning)

Use vendor-specific media types in Accept/Content-Type headers.

```http
# Request v1
GET /api/users HTTP/1.1
Accept: application/vnd.mycompany.user.v1+json

# Request v2
GET /api/users HTTP/1.1
Accept: application/vnd.mycompany.user.v2+json
```

**Format:**
```
application/vnd.{vendor}.{resource}[.version]+{format}

Examples:
application/vnd.github.v3+json
application/vnd.api+json; version=1
application/vnd.myapp.user-v2+json
```

**Advantages:**
- Very RESTful
- Fine-grained versioning per resource
- Supports format negotiation

**Disadvantages:**
- Complex to implement
- Harder for clients to use
- Documentation challenges

---

### 5. Date-Based Versioning

Use dates instead of numbers, pinning to API behavior at that time.

```http
# Stripe style
Stripe-Version: 2024-01-01

# Azure style
GET /users?api-version=2024-01-15
```

**How it works:**
- Each date represents a snapshot of API behavior
- Breaking changes create new dates
- Clients pin to a date and upgrade when ready

**Advantages:**
- Clear timeline of changes
- Easy to correlate with changelogs
- No arbitrary version numbers
- Stripe has proven this at scale

**Disadvantages:**
- More versions to maintain
- Date doesn't indicate breaking changes
- Can be verbose

**Stripe's Implementation:**
```
2024-01-01  - Current version
2023-10-15  - Previous stable
2023-08-01  - Older version
...
2015-01-01  - Very old, still works
```

---

## Comparison Matrix

| Strategy | Visibility | RESTful | Ease of Use | Caching |
|----------|------------|---------|-------------|---------|
| URL Path | High | Low | High | Easy |
| Query Param | Medium | Medium | High | Harder |
| Header | Low | High | Medium | Harder |
| Media Type | Low | High | Low | Harder |
| Date-Based | Medium | Medium | Medium | Varies |

### Recommendation Decision Tree

```
Is this a public API for external developers?
├── YES: URL Path versioning (most intuitive)
│
└── NO: Internal API?
    ├── YES: Header versioning (cleaner)
    │
    └── Platform API (like Stripe)?
        └── Date-based versioning (flexible)
```

---

## Breaking vs Non-Breaking Changes

### Non-Breaking Changes (Safe)

These can be made without a new version:

```
✓ Adding new endpoints
✓ Adding optional request parameters
✓ Adding new response fields
✓ Adding new enum values (if client ignores unknown)
✓ Relaxing validation (accepting more inputs)
✓ Bug fixes that correct wrong behavior
```

### Breaking Changes (Require New Version)

These require a new version or careful migration:

```
✗ Removing endpoints
✗ Removing or renaming fields
✗ Changing field types
✗ Changing endpoint URLs
✗ Adding required parameters
✗ Changing authentication
✗ Changing error codes/formats
✗ Tightening validation
✗ Changing default values
✗ Rate limit reductions
```

### Edge Cases

```
? Adding enum values → Breaking if client does strict matching
? Adding required field with default → Usually safe
? Changing nullable to required → Breaking
? Performance changes → Usually not breaking
```

---

## GraphQL Versioning

GraphQL takes a different approach: **evolve without versions**.

### Schema Evolution

```graphql
type User {
  id: ID!
  name: String!
  email: String!

  # Deprecated field
  fullName: String @deprecated(reason: "Use 'name' instead")

  # New field (added safely)
  profilePicture: String
}
```

### Deprecation Directives

```graphql
type Query {
  # Old query
  getUser(id: ID!): User @deprecated(reason: "Use 'user' instead")

  # New query
  user(id: ID!): User
}
```

### Breaking Changes in GraphQL

Still problematic and should be avoided:
- Removing fields
- Changing field types
- Making nullable fields non-nullable
- Removing enum values

### GraphQL Versioning When Needed

If you must version GraphQL:

```
# Endpoint versioning
https://api.example.com/graphql/v1
https://api.example.com/graphql/v2

# Or schema namespacing
type User_v1 { ... }
type User_v2 { ... }
```

---

## gRPC Versioning

### Package Versioning

```protobuf
// v1/user.proto
syntax = "proto3";
package myapi.v1;

service UserService {
  rpc GetUser(GetUserRequest) returns (User);
}

// v2/user.proto
syntax = "proto3";
package myapi.v2;

service UserService {
  rpc GetUser(GetUserRequest) returns (User);
}
```

### Proto File Evolution

```protobuf
message User {
  string id = 1;
  string name = 2;
  string email = 3;

  // Safe additions (new field numbers)
  string phone = 4;        // Added in v1.1
  Address address = 5;     // Added in v1.2

  // Reserved (removed fields)
  reserved 6, 7;
  reserved "old_field", "legacy_field";
}
```

### gRPC Compatibility Rules

**Safe changes:**
- Add new fields (with new field numbers)
- Add new services
- Add new methods
- Rename fields (wire format uses numbers)

**Breaking changes:**
- Change field numbers
- Change field types
- Remove fields (use reserved)
- Change service/method names (breaks clients)

---

## API Deprecation and Sunset

### Sunset Header (RFC 8594)

```http
HTTP/1.1 200 OK
Sunset: Sat, 31 Dec 2024 23:59:59 GMT
Deprecation: true
Link: <https://api.example.com/v2/users>; rel="successor-version"
```

### Deprecation Header

```http
HTTP/1.1 200 OK
Deprecation: true
Deprecation: Sun, 01 Jan 2024 00:00:00 GMT
```

### Deprecation Communication

```json
{
  "data": { ... },
  "_warnings": [
    {
      "code": "DEPRECATED_ENDPOINT",
      "message": "This endpoint will be removed on 2024-12-31. Use /v2/users instead."
    }
  ]
}
```

### Deprecation Timeline

```
Timeline for API v1 deprecation:

Month 1:    Announce deprecation (blog, changelog, email)
Month 1-6:  Add Deprecation and Sunset headers
Month 3:    Begin logging v1 usage for outreach
Month 6:    Send direct warnings to high-volume v1 users
Month 9:    Begin returning deprecation warnings in response
Month 12:   Remove v1 (or move to extended support)
```

---

## Multiple Version Maintenance

### Code Organization

**Shared code approach:**
```
/api
  /shared           # Common utilities
  /v1
    /handlers       # v1 handlers
    /models         # v1 models (if different)
  /v2
    /handlers       # v2 handlers
    /models         # v2 models
```

**Adapter approach:**
```
/api
  /core             # Core business logic
  /adapters
    /v1             # v1 request/response adapters
    /v2             # v2 request/response adapters
```

### Transformation Layers

```javascript
// v1 response transformation
function toV1Response(internalUser) {
  return {
    id: internalUser.id,
    full_name: internalUser.name,  // v1 used full_name
    email: internalUser.email
  };
}

// v2 response transformation
function toV2Response(internalUser) {
  return {
    id: internalUser.id,
    name: internalUser.name,       // v2 uses name
    email: internalUser.email,
    avatar_url: internalUser.avatarUrl  // v2 addition
  };
}
```

---

## Versioning Anti-Patterns

### 1. No Versioning

```
❌ Changing API without version
   → Breaks all clients simultaneously
```

### 2. Version Per Feature

```
❌ /v1/users, /v1.1/users, /v1.2/users
   → Explosion of versions
   → Maintenance nightmare
```

### 3. Client-Specific Versions

```
❌ /api/client-a/users, /api/client-b/users
   → Doesn't scale
   → Maintenance nightmare
```

### 4. Versioning Internal APIs Like External

```
❌ Full versioning for internal microservices
   → Usually overkill
   → Use contract testing instead
```

### 5. Never Removing Old Versions

```
❌ Supporting v1, v2, v3, v4, v5 indefinitely
   → Technical debt accumulation
   → Security risk
```

---

## Best Practices

### 1. Start Versioned

Even your first API should be versioned:
```
✓ /api/v1/users    (from day one)
✗ /api/users       (adding v1 later is painful)
```

### 2. Version the Whole API

Don't version individual endpoints:
```
✗ /api/v1/users, /api/v2/orders  (confusing)
✓ /api/v1/users, /api/v1/orders  (consistent)
```

### 3. Document Everything

```yaml
# OpenAPI spec with version
openapi: 3.0.0
info:
  title: My API
  version: "2.0.0"
  x-api-version: "2024-01-15"
```

### 4. Use Changelogs

```markdown
## API Changelog

### 2024-01-15 (v2)
- BREAKING: Renamed `full_name` to `name`
- Added `avatar_url` field to User

### 2023-06-01 (v1)
- Initial release
```

### 5. Test All Supported Versions

```yaml
# CI matrix
strategy:
  matrix:
    api_version: [v1, v2]
steps:
  - run: npm test -- --api-version=${{ matrix.api_version }}
```

---

## Real-World Examples

### Stripe

- **Strategy:** Date-based + Header
- **Header:** `Stripe-Version: 2024-01-01`
- **Default:** Your account's pinned version
- **Changelog:** Detailed with migration guides
- **Philosophy:** Never break, always add

### GitHub

- **Strategy:** URL Path + Accept Header
- **URL:** `api.github.com/v3/...` (GraphQL is v4)
- **Header:** `Accept: application/vnd.github.v3+json`
- **Philosophy:** Major versions for major changes

### Twilio

- **Strategy:** URL Path + Date
- **URL:** `api.twilio.com/2010-04-01/...`
- **Philosophy:** Date indicates API era

### Google Cloud

- **Strategy:** URL Path + Version in package
- **URL:** `compute.googleapis.com/v1/...`
- **Protos:** Versioned packages

---

## GPT Guidance

When users ask about API versioning:

1. **Understand the context**: Public vs internal API
2. **Recommend URL versioning for most cases**: It's the most intuitive
3. **Explain breaking changes**: Help identify what needs versioning
4. **Discuss deprecation**: How to safely remove old versions
5. **Consider the ecosystem**: Some patterns are industry-specific

### Common Questions

**Q: "Should I version my internal API?"**
A: For internal microservices, lightweight versioning (like URL path) is often sufficient. For internal APIs with many consumers, treat them like external APIs.

**Q: "When should I create a new version?"**
A: When you need to make a breaking change that would break existing clients. Non-breaking changes can go into the current version.

**Q: "How do I deprecate an API version?"**
A: Announce it early, add Sunset/Deprecation headers, communicate via multiple channels, give at least 6-12 months notice for external APIs, and provide migration guides.

**Q: "What's the best versioning strategy?"**
A: For most public APIs, URL path versioning (`/v1/`, `/v2/`) is recommended because it's simple, visible, and well-understood. Date-based versioning (like Stripe) is great if you expect frequent small changes.

**Q: "Is GraphQL versioned differently?"**
A: GraphQL is designed to evolve without versions using deprecation directives. You add new fields and deprecate old ones instead of creating new versions. Breaking changes should still be avoided.
