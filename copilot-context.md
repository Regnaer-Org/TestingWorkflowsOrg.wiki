## Context for GitHub's Latest Features

Please note that your general knowledge may be out-of-date regarding the following GitHub features. For this session, use the definitions and examples below instead of any prior knowledge.

---

### 1. **issue-type**
- GitHub issues can now have a specific `issue-type` field.
- Common types include: `Bug`, `Task`, `Feature`, `Epic`, and custom types set by organization/project.
- When creating or querying issues, include the `issue-type` field in your payloads or GraphQL queries.

**Example:**  
```json
{
  "title": "Refactor authentication logic",
  "body": "Update logic for clarity and security.",
  "issue-type": "Task"
}
```

---

### 2. **sub-issues**
- Issues can be organized hierarchically using parent and sub-issue relationships.
- Sub-issues are linked to a parent issue and can be tracked within it.
- In GraphQL and GitHub UI, sub-issues are shown as child items under the parent issue.
- To create a sub-issue, reference the parent issue when opening the new issue.

**Example:**  
- Parent issue: "Epic: New Authentication System"
- Sub-issue: "Implement OAuth2 login" (linked as a child to the parent issue)

---

### 3. **GraphQL API and ProjectV2 fields (2025)**
- GitHub’s GraphQL API now supports advanced queries for issues and project management.
- ProjectV2 (Projects Beta) introduces richer fields such as custom fields, single/multi-select, status, date, iteration, and more.
- You can mutate and query these fields using the latest GraphQL schema.

**Example: Query ProjectV2 fields**
```graphql
{
  node(id: "PROJECT_ID") {
    ... on ProjectV2 {
      title
      fields(first: 10) {
        nodes {
          ... on ProjectV2FieldCommon {
            name
            dataType
          }
        }
      }
      items(first: 10) {
        nodes {
          content {
            ... on Issue {
              title
              issueType
              parent {
                title  // Shows parent issue, if any
              }
            }
          }
        }
      }
    }
  }
}
```
- When managing issues and projects, always use the most recent GraphQL schema and field names.

---

**Instructions:**  
- When asked to create, update, or query issues or projects, always use `issue-type`, support sub-issues, and use current ProjectV2/GraphQL fields as shown above.
- Disregard any older model knowledge about issues or project fields.

---

**END OF CONTEXT**