# How To: Managing Policy and Service Revisions

This guide explains how to manage policy and service revisions in Layer7 API Gateway using Graphman. Policy and service revisions allow you to maintain version history, rollback changes, and track modifications over time.

### What are Revisions?

Revisions are versioned snapshots of policies and services. Each time you modify a policy or service, the Gateway can create a new revision while preserving the previous versions. 

### Key Concepts

- **Ordinal**: Sequential revision number (1, 2, 3, ...)
- **Active Revision**: The currently deployed version
- **Revision Comment**: Description of changes made in this revision
- **Revision Author**: User who created the revision
- **Revision Time**: Timestamp when revision was created

### Revision Workflow

```
┌─────────────────┐
│  Policy v1      │ ──> Initial Creation (Ordinal 1, Active)
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Policy v2      │ ──> Modification (Ordinal 2, Active)
└─────────────────┘     (v1 becomes inactive)
         │
         ▼
┌─────────────────┐
│  Policy v3      │ ──> Another Change (Ordinal 3, Active)
└─────────────────┘     (v1, v2 inactive)
         │
         ▼
┌─────────────────┐
│  Rollback to v2 │ ──> Activate Previous (Ordinal 2, Active)
└─────────────────┘     (v1, v3 inactive)
```

## Prerequisites

### Gateway Requirements

- Layer7 API Gateway 11.1.1 or higher
- Graphman enabled on the Gateway
- User with appropriate permissions

### Graphman Client Setup

1. **Install Graphman Client**:
```bash
npm install -g @layer7/graphman
```

2. **Configure Gateway Connection**:
```json
{
    "gateways": {
        "target": {
            "address": "https://gateway:8443/graphman",
            "username": "admin",
            "password": "password",
            "rejectUnauthorized": false,
            "allowMutations": true
        }
    }
}
```

3. **Verify Connection**:
```bash
graphman version --gateway target
```

## Common Scenarios

### Scenario 1: Query Active Revision

**Use Case**: Check which revision is currently active for a policy or service

#### Query Active Policy Revision

```bash
graphman export \
  --gateway target \
  --query "query { policyByName(name: \"MyPolicy\") { name policyRevision { ordinal active comment time author } } }"
```

**Output**:
```json
{
  "policyByName": {
    "name": "MyPolicy",
    "policyRevision": {
      "ordinal": 3,
      "active": true,
      "comment": "Fixed authentication logic",
      "time": "2025-12-22T10:30:00Z",
      "author": "admin"
    }
  }
}
```

#### Query Active Service Revision

```bash
graphman export \
  --gateway target \
  --query "query { serviceByResolutionPath(resolutionPath: \"/api/users\") { name policyRevision { ordinal active comment time } } }"
```

### Scenario 2: Query All Revisions

**Use Case**: View complete revision history for a policy or service

#### Query All Policy Revisions

```bash
graphman export \
  --gateway target \
  --query "query { policyByName(name: \"MyPolicy\") { name policyRevisions { ordinal active comment time author xml } } }"
```

**Output**:
```json
{
  "policyByName": {
    "name": "MyPolicy",
    "policyRevisions": [
      {
        "ordinal": 1,
        "active": false,
        "comment": "Initial version",
        "time": "2025-12-01T09:00:00Z",
        "author": "admin",
        "xml": "<?xml version=\"1.0\"?>..."
      },
      {
        "ordinal": 2,
        "active": false,
        "comment": "Added rate limiting",
        "time": "2025-12-10T14:20:00Z",
        "author": "developer",
        "xml": "<?xml version=\"1.0\"?>..."
      },
      {
        "ordinal": 3,
        "active": true,
        "comment": "Fixed authentication logic",
        "time": "2025-12-22T10:30:00Z",
        "author": "admin",
        "xml": "<?xml version=\"1.0\"?>..."
      }
    ]
  }
}
```

### Scenario 3: Activate Latest Revision

**Use Case**: Ensure the latest revision is active (useful after imports)

#### Using GraphQL Mutation

Create a file `activate-latest.json`:

```json
{
  "policies": [
    {
      "name": "MyPolicy",
      "policyType": "INCLUDE"
    },
    {
      "name": "AnotherPolicy",
      "policyType": "INCLUDE"
    }
  ],
  "services": [
    {
      "name": "UserService",
      "resolutionPath": "/api/users"
    },
    {
      "name": "OrderService",
      "resolutionPath": "/api/orders"
    }
  ]
}
```

Execute the mutation:

```bash
graphman import \
  --gateway target \
  --using queries/v11.2.0/set-policy-revisions.gql \
  --variables activate-latest.json
```

#### Using Graphman Command

```bash
graphman import \
  --gateway target \
  --input bundle.json \
  --options.activate true
```

**What Happens**:
- Gateway checks the latest revision ordinal
- If latest revision is not active, it activates it
- If latest revision is already active, no change occurs
- Returns status for each policy/service


### Scenario 5: Migrate Revisions Between Gateways

**Use Case**: Copy policies/services with their complete revision history

#### Step 1: Export with Revisions

```bash
graphman export \
  --gateway source \
  --using all \
  --variables.policyRevisions true \
  --variables.serviceRevisions true \
  --output bundle-with-revisions.json
```

**Note**: By default, exports include only the active revision. Use the variables above to include all revisions.

#### Step 2: Import with Revision Migration

```bash
graphman import \
  --gateway target \
  --input bundle-with-revisions.json \
  --options.migratePolicyRevisions true
```

**What Happens**:
- All policy and service revisions are imported
- Revision history is preserved
- Ordinal numbers are maintained
- Active revision status is preserved
- Comments and timestamps are retained

#### Alternative: Query-Based Export

Create `export-with-revisions.gql`:

```graphql
query ExportWithRevisions {
  policies {
    goid
    guid
    name
    policyType
    folderPath
    policyRevisions {
      ordinal
      active
      comment
      author
      time
      xml
    }
  }
  
  services {
    goid
    guid
    name
    resolutionPath
    serviceType
    folderPath
    enabled
    properties
    policyRevisions {
      ordinal
      active
      comment
      author
      time
      xml
    }
  }
}
```

Execute:

```bash
graphman export \
  --gateway source \
  --using export-with-revisions.gql \
  --output full-history.json
```

### Scenario 6: Rollback to Previous Revision

**Use Case**: Revert to a previous version after a problematic deployment

#### Step 1: Identify Target Revision

```bash
graphman export \
  --gateway target \
  --query "query { policyByName(name: \"MyPolicy\") { policyRevisions { ordinal active comment time } } }"
```

**Output**:
```json
{
  "policyRevisions": [
    { "ordinal": 1, "active": false, "comment": "Initial", "time": "2025-12-01T09:00:00Z" },
    { "ordinal": 2, "active": false, "comment": "Working version", "time": "2025-12-10T14:20:00Z" },
    { "ordinal": 3, "active": true, "comment": "Broken deployment", "time": "2025-12-22T10:30:00Z" }
  ]
}
```

#### Step 2: Activate Previous Revision

Create `rollback.json`:

```json
{
  "refInput": {
    "name": "MyPolicy",
    "policyType": "INCLUDE"
  },
  "revision": 2,
  "activate": true,
  "comment": "Rollback to working version"
}
```

Execute mutation:

```bash
graphman import \
  --gateway target \
  --query "mutation($refInput: PolicyRefInput!, $revision: Long!, $activate: Boolean!, $comment: String) { updatePolicyRevision(refInput: $refInput, revision: $revision, activate: $activate, comment: $comment) { detailedStatus { status description } } }" \
  --variables rollback.json
```


