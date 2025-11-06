Metrics sourced from Jira can provide valuable insights into the effectiveness of software development teams. This guide outlines recommended metrics and explains how to construct accurate issue queries using JQL (Jira Query Language).
## General advice
In your JQL queries, it is recommended to use *statusCategory* instead of filtering on *status* or *resolution*.

Always remove the default ORDER BY clause since it is useless for these metrics and improves performance and resource usage.
### Rationale
The statusCategory field groups workflow statuses into three standardised categories: _To Do_, _In Progress_, and _Done_. This provides a consistent and reliable way to query completed issues across different Jira workflows, regardless of how teams have named or configured their individual statuses.

Filtering by status or resolution can produce inconsistent results, especially when teams use custom status names or do not consistently apply resolution values. Using statusCategory = Done helps ensure that queries remain robust and comparable across projects.

# Configuration of the Issues Metric

| Metric name                                                 | Source Filter (issue query in JQL)                                                                                                                                                                                                                 |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Resolved quality issues of the past month                   | `project = `**EXAMPLE-PROJECT**` AND statusCategory = Done AND resolved >= -30d  AND ( "Epic Link" = `**ISSUEKEY-123**` OR labels = `**quality**` ) ORDER BY resolved DESC`                                                                        |
| User stories and bugs ready to implement                    | `project = `**EXAMPLE-PROJECT**` AND type in (Story, Bug) AND "Story Points" is not EMPTY AND statusCategory != Done AND (sprint IS EMPTY OR sprint NOT IN openSprints()) AND "Ready status" = "<font color = \"#888720\"><b>Approved</b></font>"` |
| Number of stories in progress                               | `project = `**EXAMPLE-PROJECT**` AND issuetype = Story AND statusCategory = "In Progress"`                                                                                                                                                         |
| Number of stories blocked for design                        | `project = `**EXAMPLE-PROJECT**` AND issuetype = Story AND "Ready status" = "<font color = \"#FF9933\"><b>Blocked for design</b></font>" AND statusCategory = "To Do"`                                                                             |
| Number of stories blocked for implementation                | `project = `**EXAMPLE-PROJECT**` AND issuetype = Story AND "Ready status" = "<font color = \"#FF9933\"><b>Blocked for implementation</b></font>" AND statusCategory = "To Do"`                                                                     |
| Open bug reports                                            | `project = `**EXAMPLE-PROJECT**` AND issuetype = Bug AND statusCategory != Done`                                                                                                                                                                   |
| Open security-related bug reports                           | `project = `**EXAMPLE-PROJECT**` AND labels in (`**Security_Code_Review**`) AND statusCategory != Done`                                                                                                                                            |
| Technical debt issues                                       | `project = `**EXAMPLE-PROJECT**` AND statusCategory != Done AND (labels in (TechnicalDebt, tech-dept, technicaldebt) OR "Epic Link" = EXAMPLE-ISSUEKEY)`                                                                                           |
| Total story points for technical debt issues                | `project = `**EXAMPLE-PROJECT**` AND statusCategory != Done AND (labels in (TechnicalDebt, tech-dept, technicaldebt) OR "Epic Link" = EXAMPLE-ISSUEKEY)`                                                                                           |
| Technical debt issues without story points                  | `project = `**EXAMPLE-PROJECT**` AND statusCategory != Done AND (labels in (TechnicalDebt, tech-dept, technicaldebt) OR "Epic Link" = EXAMPLE-ISSUEKEY) AND "Story Points" is EMPTY`                                                               |
| Number of manual logical test cases                         | `project = `**EXAMPLE-PROJECT**` AND issuetype = "Logical Test Case" AND "Test execution" = Manual AND issueLinkType in (tests)`                                                                                                                   |
| Completed user stories without logical test case            | `project = `**EXAMPLE-PROJECT**` AND issuetype = Story AND statusCategory = Done AND issueLinkType not in ("is tested by") AND ("Expected number of LTC's" != '0' OR "Expected number of LTC's" is EMPTY) AND resolution in (Fixed, Unresolved)`   |
| Logical test case without review                            | `project = `**EXAMPLE-PROJECT**` AND type = "Logical Test Case" AND (Approved != Yes OR Approved = EMPTY)`                                                                                                                                         |
| User stories without performance risk assessment            | `project = `**EXAMPLE-PROJECT**` AND issuetype = Story AND "Performance Risk" is EMPTY AND Sprint is not EMPTY AND Sprint != "Backlog"`                                                                                                            |
| Completed user stories with high or medium performance risk | `project = `**EXAMPLE-PROJECT**` AND issuetype = Story AND statusCategory = Done AND resolution = Fixed AND "Performance Risk" in (High, Medium)`                                                                                                  |


## Configuration of the User Story Points Metric

| Metric name                                                 | Source Filter (issue query in JQL)                                                                                                                                                                                                                 |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| User story points for ready items (that have been approved) | `project = `**EXAMPLE-PROJECT**` AND type in (Story, Bug) AND "Story Points" is not EMPTY AND statusCategory != Done AND (sprint IS EMPTY OR sprint NOT IN openSprints()) AND "Ready status" = "<font color = \"#888720\"><b>Approved</b></font>"` |
| Ready user story points                                     | `project = `**EXAMPLE-PROJECT**` AND type in (Story, Bug) AND "Story Points" is not EMPTY AND statusCategory != Done AND (sprint IS EMPTY OR sprint NOT IN openSprints())`                                                                         |
## Configuration of the Velocity Metric
(is this section necessary??)
Board id can be found in the URL when