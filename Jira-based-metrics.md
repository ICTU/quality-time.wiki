Metrics that have Jira as a source can be an effective means to look into the effectivity of development teams.
This guide advised metric that give valuable insights and how to set up the issue query correctly using JQL.

## General advice
in your JQL always use 
statusCategory = Done
in stead of status or resolution
because xxxx

## Suggested metrics and issue queries

| Metric name                               | Metric Type | Source Filter (issue query in JQL)                                                                                                                                          |
| ----------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Resolved quality issues of the past month | Issues      | `project = `**EXAMPLE-PROJECT**` AND statusCategory = Done AND resolved >= -30d  AND ( "Epic Link" = `**ISSUEKEY-123**` OR labels = `**quality**` ) ORDER BY resolved DESC` |
|                                           |             |                                                                                                                                                                             |
|                                           |             |                                                                                                                                                                             |
|                                           |             |                                                                                                                                                                             |
|                                           |             |                                                                                                                                                                             |
