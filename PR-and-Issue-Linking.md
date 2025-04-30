# 🚦 Best Practice: Require Linked Issue for All Pull Requests

Ensuring that every pull request (PR) is linked to a relevant issue is a powerful way to maintain project traceability, accountability, and a clear record of why changes were made. This page outlines the rationale, provides a sample GitHub Actions workflow, and addresses common bypass strategies and cross-repository setups.

---

## 🏆 Why Require a Linked Issue?

- **Traceability:** Every change is tied to a documented bug, feature, or task.
- **Review Efficiency:** Reviewers can easily see the context and requirements behind a PR.
- **Auditability:** Easier to track what was shipped and why, especially in regulated or large projects.

---

## 🛠️ Sample Workflow: Block Merges Without Linked Issues

Save the following workflow as `.github/workflows/require-linked-issue.yml` in your repository:

```yaml
name: Require Linked Issue

on:
  pull_request:
    types: [opened, edited, reopened, synchronize, ready_for_review]

jobs:
  require-linked-issue:
    runs-on: ubuntu-latest
    steps:
      - name: Check for linked issues
        uses: actions/github-script@v7
        with:
          script: |
            const pr = await github.rest.pulls.get({
              owner: context.repo.owner,
              repo: context.repo.repo,
              pull_number: context.payload.pull_request.number,
            });

            // Get timeline events for the PR
            const events = await github.paginate(github.rest.issues.listEventsForTimeline, {
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: pr.data.number,
              per_page: 100,
            });

            // Check for any connected issues (e.g., "Closes #123" or sidebar-linked issues)
            const linked = events.filter(e =>
              e.event === "connected" && e.source && e.source.issue
            );

            if (linked.length === 0) {
              core.setFailed('❌ This pull request must be linked to an issue (use a closing keyword or link in the sidebar).');
            } else {
              console.log('✅ Linked issues found:', linked.map(e => e.source.issue.html_url));
            }
```

### 📝 How It Works

- Runs on every PR update.
- Fails if no issue is linked (blocks merge with status check).
- Passes if at least one issue is linked (via closing keywords or sidebar).

---

## 🛡️ How to Prevent Bypassing

Two main bypass strategies require extra attention:

### 1. **Bypassing via Required Status Checks**

**How does this happen?**
- If you don't set the workflow as a "required status check" in branch protection rules, the workflow result is informational only—PRs can be merged even if the check fails.

**How to Prevent:**
1. Go to **Settings → Branches → Branch protection rules** in your repository.
2. Edit or add a rule for your main branch.
3. Under "Require status checks to pass before merging," add the check name (e.g., `require-linked-issue`).
4. Ensure "Require branches to be up to date before merging" is checked if desired.
5. Save the rule.

**Result:**  
Merges will be blocked unless the workflow passes.

---

### 2. **Force-Merging (Admin Bypass)**

**How does this happen?**
- GitHub allows admins to bypass branch protection rules by default (including required status checks).

**How to Prevent:**
1. In the same **Branch protection rules** settings, find your rule.
2. Uncheck **"Allow administrators to bypass branch protection rules."**
3. Save the rule.

**Result:**  
Not even administrators can merge PRs that fail the required status check, ensuring full enforcement.

---

## 🔄 Cross-Repository: Code/PRs in One Repo, Issues in Another

If your code lives in one repo (e.g., `org/code-repo`) and issues are tracked in another (e.g., `org/issues-repo`):

- **GitHub's "linked issue" detection only works for issues in the same repository.**
- **Closing keywords (e.g., "Closes org/issues-repo#123") do not create a sidebar-linked issue in the PR.**
- The above workflow will NOT detect cross-repo issue links with the default API.

### 🔧 Workaround

1. **Enforce a PR template:**  
   Require PR authors to include a line like:
   ```
   Linked Issue: org/issues-repo#123
   ```
   Or a URL to the issue.

2. **Modify the workflow:**  
   - Instead of checking for sidebar-linked issues, parse the PR body for a pattern like `org/issues-repo#123` or a direct issue URL.
   - Fail if not found.

#### Example: Detecting Cross-Repo Issue Links in PR Body

```yaml
      - name: Require cross-repo linked issue in PR body
        uses: actions/github-script@v7
        with:
          script: |
            const body = context.payload.pull_request.body || '';
            const crossRepoIssueRegex = /([a-zA-Z0-9_\-]+)\/([a-zA-Z0-9_\-]+)#\d+/g;
            if (!crossRepoIssueRegex.test(body)) {
              core.setFailed('❌ This pull request must reference an external issue with the format `org/repo#123` in the PR description.');
            }
```

**Recommendation:**  
- Make this check required in branch protection.
- Consider enforcing a [PR template](https://docs.github.com/en/github/building-a-strong-community/creating-a-pull-request-template-for-your-repository) that prompts for the linked issue.

---

## ✅ Summary Checklist

- [x] Add and enforce the workflow file.
- [x] Set workflow as a required status check in branch protection rules.
- [x] Disable admin bypass if strict enforcement is needed.
- [x] For cross-repo issue tracking, enforce reference in PR body and update the workflow script.

---

## 🔗 References

- [GitHub Actions: Using GitHub Script](https://github.com/actions/github-script)
- [GitHub Docs: Branch protection rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-protected-branches/about-protected-branches)
- [GitHub Docs: Creating a pull request template](https://docs.github.com/en/github/building-a-strong-community/creating-a-pull-request-template-for-your-repository)

---