# Best Practices for Linking Multiple Issues in a Pull Request Body

When linking multiple issues within the body of your pull request, follow these best practices for clarity, automation, and maintainability.

## 1. Create a Dedicated Section

Use a clear heading for the section to make it easy to find. Markdown headings are great for this.

```markdown
## Related Issues
```
or
```markdown
## Linked Issues
```

## 2. Use GitHub's Autolinking Keywords

For each issue, use one of GitHub's recognized keywords if you want the pull request to affect the issue's state (e.g., close it upon merging). Common keywords include:

*   `close`
*   `closes`
*   `closed`
*   `fix`
*   `fixes`
*   `fixed`
*   `resolve`
*   `resolves`
*   `resolved`

If you just want to reference an issue without affecting its state upon merging the PR, you can simply mention the issue number (e.g., `#123` for an issue in the same repo, or `owner/repo#123` for an issue in a different repo), or use phrases like "Addresses #123" or "Related to #123".

## 3. Use Full `owner/repo#issue_number` for Cross-Repository Issues

If any of the issues are in a different repository than the PR, you **must** use the full `owner/repo#issue_number` format. For issues in the same repository, just `#issue_number` is sufficient.

## 4. Use Markdown Lists for Clarity

A bulleted or numbered list makes it easy to read and manage multiple linked issues.

## 5. Be Consistent

Choose a style for your linking section and apply it consistently across your pull requests.

## Example Scenarios

Here are a few examples demonstrating these practices:

**Scenario 1: All issues are in the same repository as the PR, and you want to close them all.**

```markdown
## Related Issues

This PR addresses and closes the following issues:
- Closes #123
- Fixes #124
- Resolves #125
```

**Scenario 2: Issues are in different repositories, and you want to close them.**

```markdown
## Related Issues

This PR impacts issues across multiple repositories:
- Closes #101 (for an issue in this current repository)
- Fixes other-owner/other-repo#45
- Resolves my-org/another-repo#78
```

**Scenario 3: Mixed intentions (some closing, some just referencing), and mixed repositories.**

```markdown
## Related Issues

**Issues to be closed by this PR:**
- Closes #201
- Fixes common-utils-org/shared-lib-repo#55

**Other related issues (for reference):**
- Addresses #205
- Related to my-org/tracking-repo#99
```

**Scenario 4: Simple list if no specific closing action is needed for all.**

```markdown
## Linked Issues

- #301
- #302
- owner/another-repo#503
```

## Key Benefits of These Practices

*   **Clarity:** Easy for reviewers and future you to understand the scope and impact of the PR.
*   **Automation:** Correctly using keywords allows GitHub to automatically close issues when the PR is merged.
*   **Discoverability:** Creates clear two-way links. The PR will show up on each linked issue's page, and the issues will be listed on the PR.
*   **Maintainability:** If you need to add or remove linked issues, a structured list is easier to manage.scriptions more informative and leverage GitHub's features effectively.