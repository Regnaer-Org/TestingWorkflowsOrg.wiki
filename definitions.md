- We follow agile development processes
- all issues are stored in GitHub
- I currently have a daily snapshot workflow that records the latest snapshot of github issues and a copy for each day marked by its date.  Those files are located here and some samples are attached. https://github.com/Regnaer-Org/TestingWorkflowsOrg/tree/main/agilereporting
- Goal is to be able to handle agile reporting in Power BI desktop
- Limitation is that the latest snapshot alone won't allow me to do trend analysis such as how long an issue spent with a certain status or how many issues I had to move from one sprint to another of a certain issuetype.  Having to compile data from many snapshots (the daily snapshots) every time might be time consuming and resource intensive as well.
- I want to continue using the github repo for file storage and connect to Power BI online using backups of the files in my onedrive.
- I want to validate the possibility of using code or a script to create a new csv table using the daily snapshots that would capture ongoing day to day changes in issues.  I understand that there also may be some timeline event capability that might help with gathering this data if it is more effecient.
- If the output from the day over day analysis simply looked for the most recent snapshot and compared it to the previous version, perhaps it would be a more efficient way of capturing the trend data rather than having to look at every single file every day.

types of Agile reports i want to be able to create:
- Cumulative Flow (any issue type for any status change)
- Release burndown/burnup (two charts, one by stories and bugs, one by features)
- Sprint Velocity (by count of stories and bugs)
- Committment Reliability (various metrics such as: number of stories at start of sprint vs number of storied marked done by the end of the sprint.  number of tasks at start of sprint vs number of tasks marked done at the end of the sprint.)
- throughput (number of issues closed per a certain time perioud of a certain issuetype)
- Average Lead time (how long a story or bug spends in the 'ready for sprint' status before being assigned to a sprint)
- Total time blocked (total time issues spend in the blocked status)
- various other metrics

Explanation of captured fields/columns:
- project_item_id: unique node id for the project (should usually be the same)
- project_item_type	: github item type (issue, pull request)
- project_item_created_at: when the issue was created
- project_item_updated_at: when the issue was last updated
- project_item_is_archived: if the issue has been archived in project
- content_id: unique node id for an issue
- content_type	: same as project_item_type
- content_number: unique issue number. 
- content_title: title of the issue
- content_state: issue is OPEN or CLOSED
- content_url: url of the issue
- content_created_at: same as project_item_created_at
- content_updated_at: project_item_updated_at
- content_closed_at: when the issue is changed to content_state of CLOSED
- content_merged_at: when issue was merged if it is a PULL REQUEST
- author: user that created the issue
- repository: repository of the issue
- repository_owner: repository owner
- repository_name: repository name
- assignees: assignee of issue (can have more than one value)
- labels: labels (can have more than one value)
- milestone_title: title of assigned milestone. (milestones are used to define a release)
- milestone_number: milestone unique number
- milestone_state: state of milestone if open or closed
- issue_type_id: node id for issuetype
- issue_type_name: title/name of issuetype (e.g. Epic, Feature, Story, Bug, Task, impediment).  issuetype is used to define proper backlog hierarchy.
- parent_id: node id of parent issue. (Parent issue denotes hierarchy using github's sub-issue functionality)
- parent_number: unique number of parent issue
- parent_title: name/title of parent issue
- parent_url: url of parent issue
- parent_issue_type_id: id for issuetype of parent issue
- parent_issue_type_name: name/title of issuetype for parent issue
- blocked: no longer used
- business_value: not currently used but a numerical value of business value.
- days: not currently used but a day duration estimate for 'Tasks'
- effort: agile estimate in numerical value for stories and bugs
- escalate: only used for 'impediment' issuetype.  marks whether or not an impediment needs to be escalated to management.
- has_external_dependency: marks if an issue has an external dependency.
- priority: prioritization metric (most important to least important: MVP, High, Medium, Low)
- severity:  Severity of Bugs (measured by impact on system: Critical, High, Medium, Low)
- sprint: assigned iteration of an issue
- status: issue status (
- team: assigned agile delivery team	
- title: same as content_title

Explanation of Issue Statuses:
- Refining: issue is being refined or groomed
- Ready for Sprint: issue has met the definition of ready
- Committed: item has been committed to a sprint but not started yet
- In Progress: in active delivery
- Done: completed (content_state will also be closed)
- Blocked: work is being prevented from continuing on this issue


