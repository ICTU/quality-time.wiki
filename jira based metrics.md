suggestions for metrics that have jira as a source

in your JQL always use 
statusCategory = Done
in stead of status or resolution


| Metric name                               | Metric Type | Source Filter (issue query in JQL)                                                                                                                                          |
| ----------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Resolved quality issues of the past month | Issues      | `project = `**EXAMPLE-PROJECT**` AND statusCategory = Done AND resolved >= -30d  AND ( "Epic Link" = `**ISSUEKEY-123**` OR labels = `**quality**` ) ORDER BY resolved DESC` |
|                                           |             |                                                                                                                                                                             |
|                                           |             |                                                                                                                                                                             |
|                                           |             |                                                                                                                                                                             |
|                                           |             |                                                                                                                                                                             |
