Metrics sourced from Jira can provide valuable insights into the effectiveness of software development teams. This guide outlines recommended metrics and explains how to construct accurate issue queries using JQL (Jira Query Language).
## General advice
In your JQL queries, it is recommended to use *statusCategory* instead of filtering on *status* or *resolution*.
### Rationale
The statusCategory field groups workflow statuses into three standardised categories: _To Do_, _In Progress_, and _Done_. This provides a consistent and reliable way to query completed issues across different Jira workflows, regardless of how teams have named or configured their individual statuses.

Filtering by status or resolution can produce inconsistent results, especially when teams use pcustom status names or do not consistently apply resolution values. Using statusCategory = Done helps ensure that queries remain robust and comparable across projects.

## Suggested metrics and issue queries

| Metric name                               | Metric Type | Source Filter (issue query in JQL)                                                                                                                                          |
| ----------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Resolved quality issues of the past month | Issues      | `project = `**EXAMPLE-PROJECT**` AND statusCategory = Done AND resolved >= -30d  AND ( "Epic Link" = `**ISSUEKEY-123**` OR labels = `**quality**` ) ORDER BY resolved DESC` |
|                                           |             |                                                                                                                                                                             |
|                                           |             |                                                                                                                                                                             |
|                                           |             |                                                                                                                                                                             |
|                                           |             |                                                                                                                                                                             |
