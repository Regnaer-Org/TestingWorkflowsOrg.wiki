Generate release notes for all issues with the issue type of Feature, Story, or Bug assigned to the milestone ‘Release 1’ in this repository.

Use GitHub’s native issue type field (not just labels or titles) to determine the type of each issue.
Use GitHub’s native sub-issues feature to group Story issues as sub-items under their parent Feature issues. If there are nested sub-issues (e.g., Stories under other Stories), preserve this hierarchy in the output.
For each Feature, summarize what is being delivered using the body of the Feature issue and the bodies of its sub-issues (Stories), applying logical summarization to ensure clarity. If the body of any issue is blank, use the issue’s title as the summary instead.
For each Bug, summarize the fix or improvement using the Bug issue body, or the title if the body is blank.
Be aware that issue bodies may be unstructured or verbose; use reasoning and summarization to communicate only the most relevant information.
The release notes must be written in clear, plain language suitable for end users and executive managers, focusing on what value or improvement is being delivered to them.
Use only the issues and their relationships as represented in this repository’s native GitHub issue data, and do not rely on external conventions or labels.

Repository: [insert repo URL here]